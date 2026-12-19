---
description: >-
  Report crashes, hangs, and handled exceptions from .NET Framework and .NET 10
  applications on Windows with the BugSplat NuGet package.
---

# BugSplat for .NET

### Overview 👀

BugSplat for .NET adds crash reporting to .NET Framework 4.7.2+ and .NET 10+ applications on Windows. It's installed from one NuGet package, [`BugSplat`](https://www.nuget.org/packages/BugSplat), whose library, `BugSplatDotNet.dll`, is built for both runtimes from the same source, with the same API. It's built on the BugSplat native SDK: every report is a minidump that BugSplat symbolicates from the symbols you upload, so call stacks show function names, file names, and line numbers for both managed (C#) and native (C++) frames, without shipping `.pdb` files with your application.

The package contains both builds, and NuGet picks the one for your target framework. Everything else in this guide (the native runtime you ship, initialization, handled exceptions, Windows Error Reporting, and symbols) is the same for both. Where a runtime behaves differently, a note says so.

BugSplat captures crashes in two ways, and a complete integration needs both:

* **The application exception handler.** Creating a `BugSplat` instance installs it in your process. It catches unhandled managed exceptions on any thread, including the WPF dispatcher, and crashes in native code your application calls, such as access violations.
* **Windows Error Reporting (WER).** Some crashes end the process without running any of the application's exception handlers, and Windows hands them to WER instead. That includes heap corruption, `__fastfail`, `/GS` failures, fail-fasts from the .NET 10 runtime, and every unhandled exception in a WinUI 3 app. BugSplat captures these with its WER helper, `BugSplatWer.dll`, which Windows loads only after your installer registers it.

Either way, `BugSplatMonitor.exe` writes the minidump from outside your process and uploads it. BugSplat reports:

| Event                                                                                                                                        | How it's captured                                                                                                                                                  |
| -------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Unhandled managed exceptions, on any thread (including the WPF dispatcher)                                                                   | Application exception handler → minidump                                                                                                                           |
| Crashes in native code called from managed code (P/Invoke), including access violations                                                      | Application exception handler → minidump, with one mixed C#/C++ call stack                                                                                         |
| Handled exceptions you choose to report                                                                                                      | `BugSplat.Post(exception)` → minidump; your app keeps running                                                                                                      |
| Application hangs (apps with a window)                                                                                                       | Hang detection → minidump of the hung process                                                                                                                      |
| Fail-fast crashes: heap corruption, `__fastfail`, `/GS` failures, and on .NET 10 runtime fail-fasts and unhandled exceptions in WinUI 3 apps | Windows Error Reporting → `BugSplatWer.dll` → minidump (requires a registry entry; see [Windows Error Reporting](bugsplat-for-dot-net.md#windows-error-reporting)) |
| User feedback                                                                                                                                | `BugSplat.PostFeedback(...)`                                                                                                                                       |

Crashes and handled exceptions alike are reported as minidumps with BugSplat's .NET crash type, so the managed frames are named from your symbols. To rebrand or reword the crash dialog, see [Customize the Crash Dialog](bugsplat-for-dot-net.md#customize-the-crash-dialog).

### Supported Versions

| Runtime                         | Support                              |
| ------------------------------- | ------------------------------------ |
| .NET Framework 4.7.2 and later  | Supported, with the `net472` build.  |
| .NET 10 and later               | Supported, with the `net10.0` build. |
| .NET 5 through 9, and .NET Core | Not supported.                       |

BugSplat for .NET runs on **Windows** only; Linux and macOS aren't supported. It loads the native `BugSplat.dll`, which must match the architecture your application runs as. The NuGet package includes the native runtime for **x64, x86, and ARM64** and copies the matching one; the SDK download includes x64 only.

{% hint style="info" %}
**.NET 10:** your application must target .NET 10 or later to reference the `net10.0` build. BugSplat's server can name the managed frames in crashes from .NET 9 and later, but not from .NET 5 through 8 or .NET Core, whose crashes it can't fully symbolicate.
{% endhint %}

### Getting Started 🚦

Install the [`BugSplat`](https://www.nuget.org/packages/BugSplat) NuGet package:

```
dotnet add package BugSplat
```

or search for **BugSplat** in Visual Studio's NuGet Package Manager. The same package works for .NET Framework 4.7.2+ and .NET 10+ projects.

To get a feel for BugSplat before integrating it, clone the [Samples](https://github.com/BugSplat-Git/Samples) repository and try one of the [samples](bugsplat-for-dot-net.md#sample-apps): [MyDotNetFrameworkWpfCrasher](../../introduction/getting-started/posting-a-test-crash/mydotnetframeworkwpfcrasher/) for .NET Framework, or [MyDotNetWinUI3Crasher](../../introduction/getting-started/posting-a-test-crash/mydotnetwinui3crasher/) and [MyDotNetCrasher](../../introduction/getting-started/posting-a-test-crash/mydotnetcrasher/) for .NET 10. The samples are also in the [SDK download](https://app.bugsplat.com/download/bugsplat-dotnet.zip).

### Integration 🏗️

1. **Add the** [**`BugSplat`**](https://www.nuget.org/packages/BugSplat) **NuGet package**, as shown in Getting Started above. It references `BugSplatDotNet.dll` for your target framework and brings BugSplat's native runtime with it.
2.  **Ship the native runtime next to your executable.** These four files must be installed alongside your `.exe`:

    * `BugSplat.dll` starts `BugSplatMonitor.exe` from its own folder, or from your application's folder if the monitor isn't there.
    * `BugSplatMonitor.exe` captures the crash and uploads the report.
    * `BugSplatReporter.exe` shows the crash dialog. `BugSplatMonitor.exe` starts it and waits for the user to answer before uploading.
    * `BugSplatWer.dll` captures crashes that go through Windows Error Reporting.

    The package copies them to your build and `dotnet publish` output as content files; make sure your installer includes them.

    <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><p><strong>Architecture:</strong> the package copies the runtime for the architecture your application runs as. It uses your runtime identifier or <code>PlatformTarget</code> if you set one. Otherwise, a .NET 10 application gets the architecture of the .NET SDK that builds it. A .NET Framework AnyCPU application gets x86 with <em>Prefer 32-bit</em> and x64 without it. To choose explicitly, set <code>&#x3C;BugSplatNativeArchitecture></code> to <code>x64</code>, <code>x86</code>, or <code>arm64</code>.</p><p><strong>Libraries:</strong> the runtime is copied into executables and test projects. A library loaded by another application, such as a plug-in, can set <code>&#x3C;BugSplatCopyNativeFiles>true&#x3C;/BugSplatCopyNativeFiles></code>, and the files must then be deployed next to the host application's <code>.exe</code>.</p><p><strong>MSIX:</strong> <code>BugSplatMonitor.exe</code> is a plain file in the package; don't list it as an <code>&#x3C;Executable></code> in the manifest.</p></div>

    <div data-gb-custom-block data-tag="hint" data-style="warning" class="hint hint-warning"><p>BugSplat's native runtime (<code>BugSplat.dll</code>, <code>BugSplatMonitor.exe</code>, <code>BugSplatReporter.exe</code>, and <code>BugSplatWer.dll</code>) depends on the <strong>Visual C++ 2015–2022 runtime</strong> for your application's architecture: <code>MSVCP140.dll</code> and <code>VCRUNTIME140.dll</code>, plus <code>VCRUNTIME140_1.dll</code> on x64. These DLLs are <strong>not part of Windows</strong> and are missing on machines where no application has installed the redistributable. Neither the .NET Framework nor the .NET runtime includes them, so without them your application runs normally but crash reporting fails. Make sure your installer either:</p><ul><li>chains the <a href="https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist">Visual C++ Redistributable</a> installer for your architecture (<code>vc_redist.x64.exe</code>, <code>vc_redist.x86.exe</code>, or <code>vc_redist.arm64.exe</code>), or</li><li>copies those DLLs from the redistributable into your application folder alongside the BugSplat runtime files.</li></ul></div>
3. **Register `BugSplatWer.dll` with Windows Error Reporting** from your installer. Crashes that go through WER aren't reported without it, and **for a WinUI 3 application that's every crash**. See [Windows Error Reporting](bugsplat-for-dot-net.md#windows-error-reporting) below for the registry entry.
4.  **Initialize BugSplat once, as early as possible** (at the top of `Main` or `Program.cs`, or in your `App` constructor), and keep the instance for the life of the process:

    ```csharp
    using BugSplatDotNet;

    var bugsplat = new BugSplat("your-database", "YourApp", "1.0.0")
    {
        User = "fred",
        Email = "fred@example.com",
    };
    bugsplat.SetAttribute("channel", "beta");
    ```

    The database is created on the [Manage Database](https://app.bugsplat.com/v2/company/databases) page in Settings. Creating the instance installs the application exception handler and hang detection, so you don't need a handler of your own for unhandled exceptions, including WPF dispatcher exceptions and exceptions on background threads. Crashes that bypass the application's exception handlers are captured through the WER registration from step 3.
5.  **Report handled exceptions** by calling `Post` from inside the `catch` block:

    ```csharp
    try
    {
        LoadDocument(path);
    }
    catch (Exception ex)
    {
        bugsplat.Post(ex);
    }
    ```

    `Post` writes a minidump of the exception being handled and uploads it; your application keeps running. Call it inside the `catch`, while the frames of the code that threw are still on the stack, so the report shows where the exception came from. Called anywhere else, there is no exception in flight and `Post` returns `false` without reporting anything.

    `Post` doesn't return right away. When it returns depends on whether the crash dialog is shown:

    * **Crash dialog shown (the default):** `Post` returns after the user closes the dialog. The monitor uploads the report in the background, so your application doesn't wait for the upload.
    * **`QuietMode` on:** no dialog is shown, and `Post` returns after the report has been uploaded.

    Either way, call it off the UI thread if you don't want your application to wait.

    <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><p><strong>32-bit .NET Framework:</strong> the runtime unwinds the stack before a <code>catch</code> block runs, so <code>Post</code> reports where the exception was caught rather than where it was thrown. To keep the throw site, call <code>Post</code> from an exception filter, which runs before the stack unwinds:</p><pre class="language-csharp"><code class="lang-csharp">try
    {
        LoadDocument(path);
    }
    catch (Exception ex) when (Report(ex))
    {
    }

    bool Report(Exception ex)
    {
        bugsplat.Post(ex);
        return true;
    }
    </code></pre><p>Before version 8.6.2 of the package, <code>Post</code> returned <code>false</code> there and reported nothing.</p></div>
6. **Upload symbols** for every build you ship, so call stacks show function names, file names, and line numbers. See [Symbols](bugsplat-for-dot-net.md#symbols) below.
7. **Test your integration** by forcing a crash with the application running outside the Visual Studio debugger (Ctrl+F5, or `dotnet run`); the debugger intercepts the exceptions BugSplat would report. Verify that symbols were uploaded on the [Versions](https://app.bugsplat.com/v2/versions) page and that the crash appears on the [Crashes](https://app.bugsplat.com/v2/crashes) page with a symbolicated call stack. `BugSplat.IsWerEnabled` tells you whether the WER registration from step 3 is in place.

### Using the SDK Download Instead of NuGet

If you can't use NuGet, you can add BugSplat from the [SDK download](https://app.bugsplat.com/download/bugsplat-dotnet.zip) instead. Its sample projects show how to wire everything up by hand. In place of steps 1 and 2 above:

1. Reference `BugSplatDotNet.dll` from `BugSplat\dotnet\Release\net472` (.NET Framework) or `net10.0` (.NET 10).
2. Build your application for x64, since the download's native runtime is x64 only.
3. Copy `BugSplat.dll`, `BugSplatMonitor.exe`, `BugSplatReporter.exe`, and `BugSplatWer.dll` from `BugSplat\x64\Release\bin` next to your executable, and include them in your installer. Copy the `BugSplatTheme` folder too if you [customize the crash dialog](bugsplat-for-dot-net.md#customize-the-crash-dialog).

### Customize the Crash Dialog

The crash dialog's colors, fonts, layout, logo, and wording come from a theme folder that `BugSplatReporter.exe` reads at run time. To ship your own, add a folder named `BugSplatTheme` next to your project file, holding `theme.json`, `strings.en-US.json`, and any logo or translations, and write only the values you're changing:

```
YourApp.csproj
BugSplatTheme\
  theme.json
  strings.en-US.json
  logo.png
```

The package copies the folder's contents to `BugSplatTheme\` in your build output and `dotnet publish` folder, next to `BugSplatReporter.exe`, and keeps it a loose folder in a single-file publish. Without a `BugSplatTheme` folder, the dialog uses its built-in defaults.

* To keep the theme elsewhere, set `<BugSplatThemeDirectory>` to its path, relative to the project file. If that folder doesn't exist, the build fails with `BSTHEME000`.
* Every build on Windows checks the theme with `BugSplatReporter.exe --check-theme` and reports each value the dialog would ignore as a warning, `BSTHEME001` to `BSTHEME005`. Add a code to `<NoWarn>` to silence it, or set `<BugSplatCheckTheme>false</BugSplatCheckTheme>` to skip the check.
* A library that sets `<BugSplatCopyNativeFiles>true</BugSplatCopyNativeFiles>` gets the theme in its own output's `BugSplatTheme\` folder; deploy it next to the host's executable with the native files. If you copy BugSplat's files to a host yourself, copy your theme folder there as `BugSplatTheme\` too.

Links in the dialog's text work only for domains you allow in code:

```csharp
bugsplat.CrashDialogLinkDomains = new[] { "example.com" };
```

See [Crash Dialog Branding](../../education/how-tos/customize-the-crash-dialog.md) for every setting, how to preview a theme, and the rules for links.

### Replay and Breadcrumbs (experimental)

A report can carry two files that show what happened before it: breadcrumbs, one timeline of messages your code adds, and replay, the last frames your application showed. Both are off by default, need version 9.11.0 or newer of the package, and work with or without each other. Their API and file formats may change. BugSplat keeps them in memory and uploads nothing unless a report is sent.

{% hint style="warning" %}
**Breadcrumbs and replay can contain personal data.** Messages are copied as they are, and frames show whatever your application captured. Check what you add, and stop adding frames while a screen shows passwords, chat, or account or payment details.
{% endhint %}

Turn breadcrumbs on once, then add them from any thread. Nothing is recorded automatically. To keep your log messages, add them with the category `log`:

```csharp
bugsplat.SetBreadcrumbs(true);

bugsplat.AddBreadcrumb("Opened inventory");
bugsplat.AddBreadcrumb("store", BreadcrumbLevel.Warning, "Purchase failed",
    new Dictionary<string, object> { ["sku"] = "gems_100", ["attempt"] = 2 });
bugsplat.AddBreadcrumb("log", BreadcrumbLevel.Error, "Device lost");
```

BugSplat never captures the screen. For a replay, your application captures each frame, encodes it as JPEG, and passes it to BugSplat about once a second:

```csharp
bugsplat.ReplayBegin(); // keeps the latest 20 frames of up to 96 KiB each

// Each time you capture a frame:
long capturedAt = BugSplat.SessionClockUs();
// Capture the frame and encode it as a JPEG byte[], then:
bugsplat.ReplayAddFrame(jpeg, width, height, capturedAt);
```

`ReplayAddFrame` returns `false` when there is no recording, or when the frame is too large. Call `ReplayEnd` to stop recording and leave the replay out of later reports.

The limits and the `ReplayBegin` arguments are the same as in C++. See [Windows Replay and Breadcrumbs](windows/replay-and-breadcrumbs.md#limits) for both, and [Replay and Breadcrumbs](../../introduction/development/replay-and-breadcrumbs.md) for where they appear in BugSplat.

### Symbols

BugSplat symbolicates your crashes from the symbol files you upload, which is why your application doesn't need to ship its `.pdb` files. After each build, upload every `.exe`, `.dll`, and `.pdb` your application ships with [symbol-upload](../../introduction/development/working-with-symbol-files/upload-symbols-with-symbol-upload.md), using the same database, application name, and version you pass to `new BugSplat(...)`. That includes `BugSplatDotNet.pdb`, BugSplat's native PDBs, and the native PDBs of any C++ libraries you call, so mixed C#/C++ call stacks are symbolicated on both sides.

{% hint style="info" %}
**.NET Framework:** emit full Windows PDBs, the format BugSplat's symbol upload expects:

```xml
<DebugType>full</DebugType>
```

**.NET 10:** the portable PDBs the .NET SDK produces by default work as they are.
{% endhint %}

symbol-upload authenticates with a Client ID and Client Secret, which you create on the [Integrations](https://app.bugsplat.com/v2/database/integrations#oauth) page. The samples run it after every build with a `Scripts\SymbolUpload.ps1` post-build step, which reads the credentials from `Scripts\env.ps1` or the `BUGSPLAT_CLIENT_ID` and `BUGSPLAT_CLIENT_SECRET` environment variables. Building with `/p:BugSplatSymbolUpload=false` skips it, and in the samples a failed upload fails the build. Copy the script into your own project, or run symbol-upload from your build pipeline.

### Windows Error Reporting

Some crashes end the process without running any of the application's exception handlers: Windows fail-fasts the process straight through Windows Error Reporting (WER). This happens for heap corruption (for example, a native library freeing the same memory twice), `__fastfail`, and `/GS` stack-cookie failures, as well as the runtime fail-fasts and WinUI 3 crashes described below. WER is the only way BugSplat can capture these crashes. It does so through its WER helper, `BugSplatWer.dll`, which Windows loads only when its full path is listed in the registry. Your installer must create the entry, with administrator rights:

```
reg add "HKLM\SOFTWARE\Microsoft\Windows\Windows Error Reporting\RuntimeExceptionHelperModules" /v "C:\Path\To\YourApp\BugSplatWer.dll" /t REG_DWORD /d 0 /f
```

`BugSplat.IsWerEnabled` tells you at run time whether the entry is in place. See the [upgrade guide](windows/bugsplat-for-windows-upgrade-guide.md#registry-changes) for more about the registry entry.

{% hint style="info" %}
**.NET Framework:** unhandled managed exceptions and access violations reach BugSplat's application exception handler. Stack overflows and fail-fasts from native code, such as heap corruption, still go through WER.

**.NET 10:** the runtime also ends some access violations and stack overflows with a fail-fast, so only the WER helper captures them.
{% endhint %}

{% hint style="warning" %}
**WinUI 3 applications must register `BugSplatWer.dll`.** WinUI turns every unhandled exception into a fail-fast, which ends the process without running the application's exception handlers, so the WER helper is the only way BugSplat can capture a WinUI 3 app's crashes. Without the registry entry, none of its crashes are reported.

Check `IsWerEnabled` at startup and warn when the entry is missing, as the [MyDotNetWinUI3Crasher](../../introduction/getting-started/posting-a-test-crash/mydotnetwinui3crasher/) sample does:

```csharp
if (!bugsplat.IsWerEnabled)
{
    // Crashes won't be reported until BugSplatWer.dll is registered.
    System.Diagnostics.Trace.TraceWarning("BugSplat WER is not configured; crashes will not be reported.");
}
```
{% endhint %}

{% hint style="warning" %}
**Applications whose manifest sets `uiAccess="true"` must register `BugSplatWer.dll` too.** Such an app runs above the integrity level of `BugSplatMonitor.exe`, which therefore can't write its dumps, so every crash and hang is captured through WER. `Post` asks the monitor for the dump, so it reports nothing in these apps, although it still returns `true`. See [Apps with uiAccess](windows/how-the-windows-crash-reporter-works.md#apps-with-uiaccess).
{% endhint %}

### Mixed C#/C++ Crashes

When managed code calls native code through P/Invoke and the native code crashes, BugSplat reports one call stack that interleaves the C# and C++ frames, symbolicated from both the managed and the native PDBs you upload. This covers native code that faults when called from C#, native code that calls back into C# code that throws, and crashes on native threads with no managed frames at all. The [MyDotNetCrasher](../../introduction/getting-started/posting-a-test-crash/mydotnetcrasher/) sample's `native-*` and `cpp-throw` modes demonstrate each of these, and the Mixed-Mode buttons of the WPF and WinUI 3 samples show the simplest case.

### Limitations

* **Windows only.** The NuGet package supports x64, x86, and ARM64; the SDK download supports x64 only.
* **Start your application with its `.exe`.** `dotnet YourApp.dll` runs your application inside `dotnet.exe`, and BugSplat looks for `BugSplatMonitor.exe` next to `dotnet.exe` instead of your application.
* **Crashes that go through WER aren't reported without the registry entry.** That includes heap corruption, `__fastfail`, `/GS` failures, .NET 10 runtime fail-fasts, and every WinUI 3 crash (see [Windows Error Reporting](bugsplat-for-dot-net.md#windows-error-reporting)).
* **Apps with `uiAccess="true"`:** every crash and hang goes through WER, so none is reported without the registry entry, and `Post` reports nothing (see [Windows Error Reporting](bugsplat-for-dot-net.md#windows-error-reporting)).
* **Unobserved task exceptions aren't reported.** They don't crash the process, so there's no crash to capture. Observe your tasks and report failures with `Post` from a `catch`.
* **.NET 10: uncaught C++ exceptions** thrown from native code called through P/Invoke are reported from the point where the .NET runtime re-raises them, rather than from the C++ `throw`.

### Native Applications That Host .NET

How you integrate BugSplat depends on which side owns the process:

* **Your `.exe` is a .NET application**, even one that calls C++ code through P/Invoke: use the `BugSplat` package, as described above. The C++ code needs nothing extra; upload its PDBs along with your managed ones.
* **Your `.exe` is a native C++ program that loads .NET** (the .NET Framework through its hosting interfaces, or .NET 10 through `hostfxr`) and calls into managed code: integrate the native SDK, [BugSplat for Windows (C++)](windows/), in the host program instead of the `BugSplat` package, and call `SetCrashType(8)` so BugSplat resolves the managed frames in its minidumps. Initialize BugSplat before you load the runtime.

In a native host, unhandled managed exceptions are captured by the native SDK's handlers, and the call stack shows the managed frames on top of your native ones. Register `BugSplatWer.dll` as described in [Windows Error Reporting](bugsplat-for-dot-net.md#windows-error-reporting) as well: stack overflows always go through WER, and on .NET 10 so does an access violation in managed code, or in native code called from managed code, because the runtime fails fast on it.

The [MyDotNetFrameworkHostCrasher](../../introduction/getting-started/posting-a-test-crash/mydotnetframeworkhostcrasher/) (.NET Framework) and [MyDotNetHostCrasher](../../introduction/getting-started/posting-a-test-crash/mydotnethostcrasher/) (.NET 10) samples demonstrate the setup.

### API Reference 📖

| Member                                                                                                | Description                                                                                                                                                                                                                                                                                                                                                        |
| ----------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `BugSplat(string database, string application, string version)`                                       | Initializes crash reporting. Create one instance, early, and keep it for the life of the process.                                                                                                                                                                                                                                                                  |
| `static bool SetMonitorPath(string? path)`                                                            | Sets the monitor BugSplat starts, `BugSplatMonitor.exe` by default: another file name, as [Easy Anti-Cheat](windows/easy-anti-cheat.md) requires, or a relative or absolute path. Call it before constructing `BugSplat`. `BugSplatReporter.exe`, the `BugSplatTheme` folder and `BugSplatWer.dll` must be beside the monitor. Returns `false` if the path is invalid or the monitor has already started. `SetMonitorExeName` is an obsolete alias. |
| `bool Post(Exception exception)`                                                                      | Reports a handled exception as a minidump and uploads it. Call it inside the `catch` block. Returns `true` if BugSplat's monitor took the report and `false` if nothing was reported. With the crash dialog it returns when the user closes the dialog; with `QuietMode` on, after the upload.                                                                     |
| `FeedbackResult PostFeedback(string group, string? description = null, string[]? attachments = null)` | Posts user feedback. `group` is the category the report is filed under, such as `Bug`, `Friction`, `Configuration`, or `Idea`. Put the specifics of one report in `description`. The result's `Success`, `CrashId`, and `InfoUrl` describe the report. It blocks while the report is uploaded, so call it off the UI thread.                                       |
| `string User`, `Email`, `Key`, `Description`, `Notes`                                                 | Default values stamped on every report.                                                                                                                                                                                                                                                                                                                            |
| `void SetAttribute(string name, string value)`                                                        | Adds a custom attribute to every report.                                                                                                                                                                                                                                                                                                                           |
| `bool AddAttachment(string filePath)`                                                                 | Attaches a file to every report.                                                                                                                                                                                                                                                                                                                                   |
| `SetBreadcrumbs`, `AddBreadcrumb`, `ReplayBegin`, `ReplayAddFrame`, `ReplayEnd`, `static long SessionClockUs()` | Experimental. See [Replay and Breadcrumbs](bugsplat-for-dot-net.md#replay-and-breadcrumbs-experimental). |
| `bool QuietMode`                                                                                      | Set to `true` to suppress the crash dialog; reports are still uploaded.                                                                                                                                                                                                                                                                                            |
| `string[] CrashDialogLinkDomains`                                                                     | The domains, and their subdomains, that links in the crash dialog's text may open, for example `new[] { "example.com" }`. Only `https` links work. By default no domain is allowed, and links are shown as plain text. See [Links in the Dialog](../../education/how-tos/customize-the-crash-dialog.md#links-in-the-dialog).                                       |
| `MiniDumpType MiniDumpType`                                                                           | The minidump type for crash reports and `Post`. The default, `MiniDumpType.Normal`, is enough for BugSplat to name the managed frames. Larger types, such as `WithPrivateReadWriteMemory` or `WithFullMemory`, are written only when [full memory dumps](windows/full-memory-dumps.md) are enabled for your database; otherwise BugSplat writes a normal minidump. |
| `bool IsWerEnabled`                                                                                   | Whether `BugSplatWer.dll` is registered with Windows Error Reporting.                                                                                                                                                                                                                                                                                              |
| `bool IsInitialized`                                                                                  | Whether crash reporting is installed for this process.                                                                                                                                                                                                                                                                                                             |

### Upgrading From the Legacy .NET Framework SDK

The previous .NET Framework SDK (`BugSplat.CrashReporter`) has been replaced by BugSplat for .NET. To upgrade:

| Legacy SDK                                                                                                                                 | BugSplat for .NET                                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `BugSplat.CrashReporter.Init(database, app, version)`                                                                                      | `new BugSplat(database, app, version)`                                                                                                                                 |
| Subscribing `AppDomainUnhandledExceptionHandler`, `DispatcherUnhandledExceptionHandler`, and `TaskSchedulerUnobservedTaskExceptionHandler` | Nothing: unhandled exceptions are captured by the constructor                                                                                                          |
| `CrashReporter.createReport(exception)` for handled exceptions                                                                             | `bugsplat.Post(exception)`, inside the `catch`                                                                                                                         |
| Referencing `BugSplatDotNet.dll` from the SDK download                                                                                     | The [`BugSplat`](https://www.nuget.org/packages/BugSplat) NuGet package                                                                                                |
| Shipping `BsSndRpt.exe`, `BugSplatDotNet.dll`, and `BugSplatRc.dll`                                                                        | Shipping `BugSplatDotNet.dll` plus `BugSplat.dll`, `BugSplatMonitor.exe`, `BugSplatReporter.exe`, and `BugSplatWer.dll`, which the NuGet package copies to your output |
| Editing `BugSplatRc.dll` to change the crash dialog                                                                                        | A [`BugSplatTheme` folder](bugsplat-for-dot-net.md#customize-the-crash-dialog) in your project                                                                         |
| Any CPU                                                                                                                                    | Any architecture with the NuGet package, which copies the matching native runtime; x64 with the SDK download                                                           |
| SendPdbs                                                                                                                                   | [symbol-upload](../../introduction/development/working-with-symbol-files/upload-symbols-with-symbol-upload.md)                                                         |

### Sample Apps

| Sample                                                                                                                | Runtime                             | What it shows                                                               |
| --------------------------------------------------------------------------------------------------------------------- | ----------------------------------- | --------------------------------------------------------------------------- |
| [MyDotNetFrameworkWpfCrasher](../../introduction/getting-started/posting-a-test-crash/mydotnetframeworkwpfcrasher/)   | .NET Framework 4.7.2                | A WPF app with a button for each kind of report                             |
| [MyDotNetFrameworkHostCrasher](../../introduction/getting-started/posting-a-test-crash/mydotnetframeworkhostcrasher/) | .NET Framework 4.7.2, hosted by C++ | A native C++ program that crashes in the C# code it calls                   |
| [MyDotNetHostCrasher](../../introduction/getting-started/posting-a-test-crash/mydotnethostcrasher/)                   | .NET 10, hosted by C++              | A native C++ program that loads .NET 10 and crashes in the C# code it calls |
| [MyDotNetWinUI3Crasher](../../introduction/getting-started/posting-a-test-crash/mydotnetwinui3crasher/)               | .NET 10                             | A WinUI 3 app with a button for each kind of report                         |
| [MyDotNetCrasher](../../introduction/getting-started/posting-a-test-crash/mydotnetcrasher/)                           | .NET 10                             | A console app with a mode for every crash, including mixed C#/C++ crashes   |
