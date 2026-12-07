---
description: >-
  Testing crashes in .NET 10 code hosted by a native C++ application with the
  sample 'MyDotNetHostCrasher'
---

# MyDotNetHostCrasher (C++ hosting .NET)

`MyDotNetHostCrasher` is for applications that are native C++ programs which load .NET 10 and call into C# code. The sample's C++ program initializes the [BugSplat native SDK](../../../../sdks/desktop/windows/), loads the .NET 10 runtime through `hostfxr`, and calls into a C# library that crashes. The report's call stack shows the C# frames on top of the C++ program's own frames. If your program loads the .NET Framework instead, see [MyDotNetFrameworkHostCrasher](../mydotnetframeworkhostcrasher/).

To get started, clone the [Samples](https://github.com/BugSplat-Git/Samples) repository, or [download the BugSplat SDK for .NET](https://app.bugsplat.com/download/bugsplat-dotnet.zip) and unzip it. You'll need Visual Studio with the C++ desktop workload and the `v143` build tools, and the [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0), which provides the .NET hosting headers and `nethost` library.

1. Open `MyDotNetHostCrasher.sln` with Visual Studio 2022+.
2. Define a value for `BUGSPLAT_DATABASE` in `Samples\MyDotNetHostCrasher\MyDotNetHostCrasher.h`.
3. Create a Client ID and Client Secret pair for your BugSplat database on the [Integrations](https://app.bugsplat.com/v2/database/integrations#oauth) page.
4. Create a file `Samples\MyDotNetHostCrasher\Scripts\env.ps1` and populate it with the following (being sure to substitute your `your-client-id` and `your-client-secret` values from the previous step):

```powershell
$BUGSPLAT_CLIENT_ID = "your-client-id"
$BUGSPLAT_CLIENT_SECRET = "your-client-secret"
```

5. Build the solution for **x64**, **x86**, or **ARM64**. It builds the C# library (`MyDotNetHostCrasherManaged`) and the C++ program, copies the C# library next to the program, and a post-build step uploads their executables, DLLs, and `.pdb` files to BugSplat. The machine that runs the sample needs a .NET 10 runtime of the same architecture.
6. To report the crashes marked **WER** below, register `BugSplatWer.dll` with Windows Error Reporting as described in [Windows Error Reporting](../../../../sdks/desktop/bugsplat-for-dot-net.md#windows-error-reporting). The program prints a warning at startup when it isn't registered.
7. Run the program from a command prompt with one of the crash options below, outside of the Visual Studio debugger, for example:

```
MyDotNetHostCrasher.exe /DeepThrow
```

| Option | What happens in the C# code | Reported through |
| --- | --- | --- |
| `/Throw` | Throws an unhandled exception. | BugSplat's exception handler |
| `/DeepThrow` | Throws an unhandled exception four methods deep. | BugSplat's exception handler |
| `/Thread` | Throws an unhandled exception on a worker thread. | BugSplat's exception handler |
| `/AccessViolation` | Writes to an invalid address. | WER |
| `/NativeCallback` | Calls back into a C++ function in the host program that crashes (C++ → C# → C++). | WER |
| `/NoCrash` | Returns to the C++ program without crashing. | — |

Add `/Quiet` to skip the crash dialog. Run the program with no arguments to see every option.

8. When the crash dialog appears, click **Send report**, then open the crash from the BugSplat [Dashboard](https://app.bugsplat.com/v2/dashboard) to see the combined C# and C++ call stack with file names and line numbers.

### How It Works

BugSplat is initialized in the C++ program, before the .NET runtime loads, so its exception handling is in place when the C# code runs. The program calls `SetCrashType(8)`, which tells BugSplat to resolve the managed (C#) frames in its minidumps. To report crashes from your own C++ application that hosts .NET, follow [BugSplat for Windows (C++)](../../../../sdks/desktop/windows/), add that same call, and register `BugSplatWer.dll` in your installer. If your application is a managed .NET program instead, use [BugSplat for .NET](../../../../sdks/desktop/bugsplat-for-dot-net.md).

An unhandled C# exception reaches BugSplat's exception handler in the C++ program, which captures the crash. For an access violation, whether in C# or in C++ code called from C#, .NET 10 instead ends the process immediately with a "fail fast", which skips every exception handler in the process. Those crashes, and stack overflows, reach BugSplat only through Windows Error Reporting, which is why `BugSplatWer.dll` must be registered.
