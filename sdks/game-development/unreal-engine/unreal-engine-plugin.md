# Unreal Engine Plugin

{% hint style="danger" %}
The symbol-upload step in this plugin is designed for developer evaluation only! Do not release builds with Client ID and Client Secret in DefaultEngine.ini. Instead, upload symbols with the [BugSplat CLI](../../../introduction/development/working-with-symbol-files/upload-symbols-with-the-bugsplat-cli.md) as a step in your production build pipeline. Create the pair with the **symbols** scope, which can only upload symbols.
{% endhint %}

### 🏗 Installation

You may choose to add BugSplat through the Unreal Marketplace or add the plugin to your Unreal project manually.

#### Install from Marketplace

[Install BugSplat from the Unreal Marketplace](https://www.unrealengine.com/marketplace/en-US/product/bugsplat)

#### Install Manually

1. Navigate to your project folder containing your `[ProjectName].uproject` file.
2. Create a `Plugins` folder if it does not already exist.
3. Create a `BugSplat` folder in the `Plugins` folder and copy the contents of this repo into the `BugSplat` folder.
4. In the Unreal Editor, ensure you can access the BugSplat plugin via `Edit > Project Settings` and scroll to the `BugSplat` section under `Plugins`.

### ⚙️ Configuration

BugSplat's Unreal plugin currently supports adding crash reporting to Windows, macOS, Linux, Android, and iOS games. With a few clicks, the BugSplat plugin can be configured to automatically upload symbol files so crash report stack traces display function names and line numbers.

To get started, generate a Client ID and Client Secret via the [Integrations](https://app.bugsplat.com/v2/database/integrations#oauth) page.

Next, open the BugSplat plugin menu in the Unreal Editor via `Edit > Project Settings`. Scroll to the `BugSplat` section of `Project Settings` and add values for `Database`, `Application`, `Version`, `Client ID`, and `Client Secret`:

<figure><img src="../../../.gitbook/assets/image (2) (1) (1).png" alt=""><figcaption></figcaption></figure>

#### Windows, macOS, and Linux

BugSplat leverages Unreal's `CrashReportClient` to provide crash reporting for Windows, macOS, and Linux games. Be sure to update your project settings and enable `Include Crash Reporter` and `Include Debug Files in Shipping Builds`:

<figure><img src="../../../.gitbook/assets/image (56).png" alt=""><figcaption></figcaption></figure>

To configure `CrashReportClient` to post to BugSplat, the `DataRouterUrl` value needs to be added to `DefaultEngine.ini`. The `bugsplat-unreal` plugin automatically updates the value for `DataRouterUrl` when the `Update Engine DataRouterUrl` option is enabled. Please note the `DataRouterUrl` value is global and is shared across all packaged builds created by the affected engine. To override the `DataRouterUrl` value a package build uses, you may optionally use the `Update Packaged Game INI` button under the `Tools` section.

In order to get function names and line numbers in crash reports, you'll need to upload your game's `.exe`, `.dll`, and `.pdb` files. To upload debug symbols for each build, ensure that the `Enable Automatic Symbol Uploads` option is selected. When selected, the plugin writes a script that runs `bugsplat symbols upload` from the [BugSplat CLI](../../../introduction/development/working-with-symbol-files/upload-symbols-with-the-bugsplat-cli.md), and the script runs automatically when your game is built. The plugin downloads the BugSplat CLI version it needs before the build.

{% hint style="info" %}
Plugin versions before 2.0.0 used the [symbol-upload](https://github.com/BugSplat-Git/symbol-upload) tool. After upgrading, change any BugSplat setting in Project Settings (for example, toggle `Enable Automatic Symbol Uploads` off and on) so the plugin rewrites its upload script. Until then, symbol uploads are skipped with a warning.
{% endhint %}

**macOS**

To create a `.dSYM` file for a macOS build invoke `RunUAT.command` with the `-EnableDSym` flag per the example below:

```
../../../Engine/Build/BatchFiles/Mac/Build.sh -Project="../../my-unreal-crasher/MyUnrealCrasher.uproject" MyUnrealCrasher Mac Development -NoEditor -EnableDSym -TargetPath="~/Desktop/UnrealEngine"
```

#### iOS and Android

Before attempting to use the BugSplat plugin to capture crashes on Mobile, please ensure you've completed the [iOS](https://docs.unrealengine.com/5.0/en-US/setting-up-an-unreal-engine-project-for-ios/) and [Android](https://docs.unrealengine.com/5.0/en-US/android-support-for-unreal-engine/) quickstart guides.

To enable crash reporting, ensure the `Enable iOS Crash Reporting` and `Enable Android Crash Reporting` options are selected. Also, ensure that `Enable Automatic Symbol Uploads` is checked so that your crash reports contain function names and line numbers.

**iOS**

iOS crash reporting needs Unreal Engine 5.3 or newer, with the modern Xcode workflow (`bUseModernXcode`) that 5.3 turned on by default. For iOS games on Unreal Engine 5.2 or older, or on a newer version with that workflow turned off, use [version 1.10.0](https://github.com/BugSplat-Git/bugsplat-unreal/releases/tag/v1.10.0) of the plugin.

{% hint style="warning" %}
The Unreal iOS project's build process includes a `Build Phase called Generate dSYM for archive, and strip`, which executes after the Unreal PostBuildSteps. However, this Build Phase must complete before the `dSYM` file (debug symbols) is generated. Due to this timing, BugSplat cannot upload the `dSYM` immediately during the initial build. Instead, BugSplat will upload the `dSYM` during the next incremental build in Xcode. Alternatively, you can follow the [example](https://github.com/BugSplat-Git/bugsplat-apple/blob/main/Symbol_Upload_Examples/Build-Phase-symbol-upload.sh) in our bugsplat-apple repo to configure a custom Build Phase for symbol uploads.
{% endhint %}

To get function names and line numbers in your iOS crash reports, please make the following changes in the `iOS` section of `Project Settings`.

| Option                                                 | Value |
| ------------------------------------------------------ | ----- |
| Generate dSYMs for code debugging and profiling        | true  |
| Generate dSYMs as a bundle for third-party crash tools | true  |
| Support bitcode in shipping                            | false |

Note that sometimes iOS applications won't crash while the USB cable is connected. If this happens, disconnect the USB cable and re-run the application to trigger a crash.

**Android**

On Android 12 and later, a native crash is sent the next time the game is launched, so a crash isn't sent until the player opens the game again. The report carries the log, replay and breadcrumbs of the run that crashed. The plugin keeps these files for the last five runs, so a crash that still can't be sent after more launches than that arrives without them. Attachments past 20 MB in total are skipped. On Android 8–11, crashes are captured and sent at crash time.

{% hint style="info" %}
Unreal writes its log to shared storage by default, where a game built for a current Android SDK can't write, so reports arrive without the log. To include it, turn on `Use ExternalFilesDir for UnrealGame files?` in the Android project settings. Shipping builds have no log unless you enable logging for them. Replay and breadcrumbs don't depend on this setting.
{% endhint %}

{% hint style="warning" %}
Code is aggressively optimized when building for Android. Oftentimes, Unreal's build process optimizes away code that generates simple errors used in testing. To test a null pointer dereference, you can add the `volatile` keyword to work around compiler optimizations.
{% endhint %}

Fatal Errors on Android raise a `SIGTRAP` and require extra configuration so that they can be reported to BugSplat.

<details>

<summary>Click to reveal Android Error Output Device code</summary>

[MyUnrealCrasherErrorOutputDevice.h](https://github.com/BugSplat-Git/my-unreal-crasher/blob/b0a805505a661d6729657bcae724e64dea31484b/Source/MyUnrealCrasher/MyUnrealCrasherAndroidErrorOutputDevice.h)

```cpp
#pragma once

#include "CoreMinimal.h"
#include "Misc/OutputDeviceError.h"

#if PLATFORM_ANDROID
class FMyUnrealCrasherAndroidErrorOutputDevice : public FOutputDeviceError
{
public:
	virtual ~FMyUnrealCrasherAndroidErrorOutputDevice() {}
	
	virtual void Serialize(const TCHAR* V, ELogVerbosity::Type Verbosity, const FName& Category) override;
	virtual void HandleError() override;
	
	static FOutputDeviceError* GetErrorOutputDevice();
	
private:
	void RequestExit(bool Force, const TCHAR* CallSite);
};
#endif
```

[MyUnrealCrasherErrorOutputDevice.cpp](https://github.com/BugSplat-Git/my-unreal-crasher/blob/b0a805505a661d6729657bcae724e64dea31484b/Source/MyUnrealCrasher/MyUnrealCrasherAndroidErrorOutputDevice.cpp)

```cpp
#include "MyUnrealCrasherAndroidErrorOutputDevice.h"

#include "CoreMinimal.h"
#include "CoreGlobals.h"
#include "Misc/OutputDevice.h"
#include "Misc/OutputDeviceHelper.h"
#include "Misc/App.h"
#include "Misc/CoreDelegates.h"
#include "Misc/FeedbackContext.h"
#include "HAL/PlatformMisc.h"
#include "HAL/PlatformCrt.h"

#if PLATFORM_ANDROID
#include "Android/AndroidPlatform.h" // For LogAndroid

FOutputDeviceError* FMyUnrealCrasherAndroidErrorOutputDevice::GetErrorOutputDevice()
{
	static FMyUnrealCrasherAndroidErrorOutputDevice ErrorOutputDevice;
	return &ErrorOutputDevice;
}

void FMyUnrealCrasherAndroidErrorOutputDevice::Serialize( const TCHAR* Msg, ELogVerbosity::Type Verbosity, const class FName& Category )
{
	FPlatformMisc::LowLevelOutputDebugString(*FOutputDeviceHelper::FormatLogLine(Verbosity, Category, Msg, GPrintLogTimes));

	static int32 CallCount = 0;
	int32 NewCallCount = FPlatformAtomics::InterlockedIncrement(&CallCount);
	if(GIsCriticalError == 0 && NewCallCount == 1)
	{
		// First appError.
		GIsCriticalError = 1;

		FCString::Strncpy(GErrorExceptionDescription, Msg, UE_ARRAY_COUNT(GErrorExceptionDescription));
	}
	else
	{
		UE_LOG(LogAndroid, Error, TEXT("Error reentered: %s"), Msg);
	}

	if (GIsGuarded)
	{
		UE_DEBUG_BREAK();
	}
	else
	{
		HandleError();
		RequestExit(true, TEXT("MyUnrealCrasherAndroidErrorOutputDevice::Serialize.!GIsGuarded"));
	}
}

void FMyUnrealCrasherAndroidErrorOutputDevice::HandleError()
{
	static int32 CallCount = 0;
	int32 NewCallCount = FPlatformAtomics::InterlockedIncrement(&CallCount);

	if (NewCallCount != 1)
	{
		UE_LOG(LogAndroid, Error, TEXT("HandleError re-entered."));
		return;
	}
	
	GIsGuarded = 0;
	GIsRunning = 0;
	GIsCriticalError = 1;
	GLogConsole = NULL;
	GErrorHist[UE_ARRAY_COUNT(GErrorHist) - 1] = 0;

	// Dump the error and flush the log.
#if !NO_LOGGING
	FDebug::LogFormattedMessageWithCallstack(LogAndroid.GetCategoryName(), __FILE__, __LINE__, TEXT("=== Critical error: ==="), GErrorHist, ELogVerbosity::Error);
#endif
	
	GLog->Panic();

	FCoreDelegates::OnHandleSystemError.Broadcast();
	FCoreDelegates::OnShutdownAfterError.Broadcast();
}


void FMyUnrealCrasherAndroidErrorOutputDevice::RequestExit( bool Force, const TCHAR* CallSite)
{

#if PLATFORM_COMPILER_OPTIMIZATION_PG_PROFILING
	// Write the PGO profiling file on a clean shutdown.
	extern void PGO_WriteFile();
	if (!GIsCriticalError)
	{
		PGO_WriteFile();
		// exit now to avoid a possible second PGO write when AndroidMain exits.
		Force = true;
	}
#endif

	UE_LOG(LogAndroid, Log, TEXT("FMyUnrealCrasherAndroidErrorOutputDevice::RequestExit(%i, %s)"), Force,
		CallSite ? CallSite : TEXT("<NoCallSiteInfo>"));
	if (GLog)
	{
		GLog->Flush();
	}

	if (Force)
	{
		abort(); // Abort to trigger a crash report
	}
	else
	{
		RequestEngineExit(TEXT("Android RequestExitWithCrashReporting")); // Called regardless in our version to set up the crash context
	}
}
#endif
```

[MyUnrealCrasherGameInstance.h](https://github.com/BugSplat-Git/my-unreal-crasher/blob/b0a805505a661d6729657bcae724e64dea31484b/Source/MyUnrealCrasher/MyUnrealCrasherGameInstance.h)

```cpp
#pragma once

#include "CoreMinimal.h"
#include "Engine/GameInstance.h"
#include "MyUnrealCrasherGameInstance.generated.h"

UCLASS()
class MYUNREALCRASHER_API UMyUnrealCrasherGameInstance : public UGameInstance
{
	GENERATED_BODY()

public:
	virtual void Init() override;
};
```

[MyUnrealCrasherGameInstance.cpp](https://github.com/BugSplat-Git/my-unreal-crasher/blob/b0a805505a661d6729657bcae724e64dea31484b/Source/MyUnrealCrasher/MyUnrealCrasherGameInstance.cpp)

```cpp
//  Copyright © BugSplat. All rights reserved.
#include "MyUnrealCrasherGameInstance.h"
#include "MyUnrealCrasherAndroidErrorOutputDevice.h"

#if PLATFORM_ANDROID
#include <android/log.h>
#endif

void UMyUnrealCrasherGameInstance::Init()
{
	Super::Init();
	UE_LOG(LogTemp, Log, TEXT("MyUnrealCrasherGameInstance::Init - Setting custom error output device"));

#if PLATFORM_ANDROID
	GError = FMyUnrealCrasherAndroidErrorOutputDevice::GetErrorOutputDevice();
#endif
}
```

</details>

**Setting Attributes (iOS and Android)**

The BugSplat plugin automatically adds several attributes from the crash context at initialization time. These attributes are not updated automatically after initialization. If you'd like to update them or add new ones, use the `SetAttribute` and `RemoveAttribute` functions.

To call `SetAttribute` from C++, add `BugSplatRuntime` to your module's `PrivateDependencyModuleNames` in your `.Build.cs` file:

```csharp
PrivateDependencyModuleNames.AddRange(new string[] { "BugSplatRuntime" });
```

Then include the header and call `SetAttribute`:

```cpp
#include "BugSplatAttributes.h"

UBugSplatAttributes::SetAttribute(TEXT("userId"), TEXT("12345"));
```

`SetAttribute` is also available as a Blueprint node under the BugSplat category.

**Hang Detection (iOS and Android)**

The BugSplat plugin reports fatal hangs on both mobile platforms: Application Not Responding (ANR) on Android and main-thread hangs on iOS. Reports appear alongside crashes in the BugSplat dashboard and upload on the launch _after_ the hang.

On Android, detection is automatic once `Enable Android Crash Reporting` is checked. It uses the [`ApplicationExitInfo`](https://developer.android.com/reference/android/app/ApplicationExitInfo) API and requires Android 11+ (API 30+); on older versions it is silently a no-op. See the [Android ANR Detection](../../mobile/android.md#anr-detection) docs for SDK-level detail.

On iOS, the plugin enables `enableHangDetection` with a `hangDetectionThreshold` of `2.0` seconds during init. No app code is required beyond having `Enable iOS Crash Reporting` checked. Only fatal hangs (watchdog kill or force-quit) are reported; hangs where the main thread eventually resumes are discarded. See the [iOS Hang Detection](../../mobile/ios.md#hang-detection) docs for the underlying behavior and configuration knobs.

{% hint style="info" %}
iOS hang detection is suppressed while a debugger is attached. To verify on-device, detach the debugger and launch the app from the home screen before triggering a hang.
{% endhint %}

To trigger a test hang from Blueprint or C++, the plugin exposes:

```cpp
// Blueprint-callable. On Android, blocks the main thread via BugSplat.hang();
// on iOS, sleeps the main thread until the OS watchdog terminates the app.
// On desktop, logs a warning and is a no-op.
UFUNCTION(BlueprintCallable, Category = "BugSplat")
static void GenerateHang();

// BlueprintPure platform checks. Use IsMobile to gate UI to Android + iOS.
UFUNCTION(BlueprintPure, Category = "BugSplat")
static bool IsAndroid();

UFUNCTION(BlueprintPure, Category = "BugSplat")
static bool IsIOS();

UFUNCTION(BlueprintPure, Category = "BugSplat")
static bool IsMobile();
```

A typical demo wiring binds a button's `OnClicked` to `GenerateHang` and its `Visibility` to a function returning `Visible` when `IsMobile` is true and `Collapsed` otherwise. After a hang, relaunch the app once. The report uploads in the background on init.

#### Xbox, PlayStation, and Nintendo Switch 2

BugSplat can provide instructions for implementing Unreal crash reporting on Xbox, PlayStation, and Nintendo Switch 2. Please email us at [support@bugsplat.com](mailto:support@bugsplat.com) for more info.

#### Replay (experimental)

Replay attaches the last few seconds of screenshots to each crash report as `replay.bsr`, so you can see what was on screen before the crash. It is off by default, and experimental: its settings, API and file format may change.

{% hint style="warning" %}
**Privacy:** Replay takes screenshots of everything your game shows on screen, including names, chat, payment details and anything a player types. Pause replay while a screen that shows any of these is open.
{% endhint %}

To turn it on, select `Enable Replay` in the `Replay (Experimental)` section of the BugSplat project settings. Nothing is uploaded unless a crash report is sent.

Pause and resume capture from Blueprint with the `Pause BugSplat Replay` and `Resume BugSplat Replay` nodes. From C++, add `BugSplatReplay` to your module's dependencies and call:

```cpp
#include "BugSplatReplay.h"

UBugSplatReplay::Pause();
UBugSplatReplay::Resume();
```

Replay is attached on Windows (Unreal Engine 5.6 and newer), macOS and Linux (5.8 and newer), Android and iOS. On iOS, and on Android 12 and later, the report is sent at the next launch, with the replay from the run that crashed. For the settings, ensure reports and custom crash handling, see the full [Replay and Breadcrumbs](replay-and-breadcrumbs.md) documentation.

#### Breadcrumbs (experimental)

Breadcrumbs are one timeline of what happened before the crash: events the plugin records on its own, your game's log warnings and errors (added with category `log`), and breadcrumbs your code adds. They are off by default, and experimental: their settings, API and file format may change.

{% hint style="warning" %}
**Privacy:** Breadcrumbs can contain personal data. Log messages, network errors and ensure messages are copied as they are, and can include player names, IP addresses or file paths. To leave log messages out, clear `Log Lines`.
{% endhint %}

To turn them on, select `Enable Breadcrumbs` in the `Breadcrumbs (Experimental)` section of the BugSplat project settings. The plugin then adds breadcrumbs for map loads, network failures and other events, and for log messages at warning level and above, with the log category in their data. The latest 256 are kept.

For steps your log doesn't contain, add your own breadcrumbs from Blueprint with the `Add Breadcrumb` node, or from C++ after adding `BugSplatBreadcrumbs` to your module's dependencies:

```cpp
#include "BugSplatBreadcrumbs.h"

FBugSplatBreadcrumbs::Add(TEXT("Purchase started"));
FBugSplatBreadcrumbs::Add(TEXT("Purchase started"), TEXT("store"), EBugSplatBreadcrumbLevel::Info, { { TEXT("sku"), TEXT("gems_100") } });
```

While breadcrumbs are off, `Add` does nothing, so calls can stay in your game. Breadcrumbs are attached as `breadcrumbs.bsb` on the same platforms as replay. For the automatic sources, `OnBeforeAdd` and custom crash handling, see the full [Replay and Breadcrumbs](replay-and-breadcrumbs.md) documentation.

### 🏃 Usage

Once you've installed the plugin, add the following C++ snippet to your game to generate a sample crash.

```cpp
UE_LOG(LogTemp, Fatal, TEXT("BugSplat!"));
```

Run your application and submit a crash report.

On Desktops, submit a crash report via the Unreal CrashReportClient dialog that appears at crash time. We have developed a handy guide on how you can customize the Unreal CrashReportClient dialog that is available [here](https://blog.bugsplat.com/customizing-the-unreal-engine-crash-report-client/).

On iOS, after a crash occurs, restart the game and tap the `Send Report` option when prompted. On Android, crashes are submitted automatically: at crash time on Android 8–11, and the next time the game is launched on Android 12 and later.

Once you've submitted a crash report, navigate to the [Crashes](https://app.bugsplat.com/v2/crashes) page. On the Crashes page, click the link in the ID column.

If everything is configured correctly, you should see something that resembles the following:

<figure><img src="../../../.gitbook/assets/image (57).png" alt=""><figcaption></figcaption></figure>

### 💬 User Feedback

In addition to crash reporting, BugSplat supports collecting non-crashing user feedback such as bug reports and feature requests. Feedback reports appear in BugSplat with the "User Feedback" type, and reports with the same group are listed together as one crash group.

The BugSplat Unreal plugin provides two ways to collect user feedback:

#### Built-in Feedback Dialog

The plugin includes a ready-to-use feedback dialog. To add it to your game:

1. Open any Widget Blueprint (e.g., your HUD or main menu).
2. Add a **Button** widget and position it where you'd like the feedback trigger to appear.
3. In the button's **Events** section, click the **+** next to **On Clicked**.
4. In the Event Graph, search for **Show Feedback Dialog** (under the BugSplat category) and connect it to the On Clicked event.

The dialog includes a **Group** field for the category the feedback is filed under (such as `Bug`, `Friction`, or `UX (Menus)`), an optional description, and an "Include application logs" checkbox that attaches the Unreal Engine log file. Crash context attributes (engine version, platform, CPU, GPU, memory, OS) are included automatically with every submission.

#### Custom Feedback UI

If you'd prefer to build your own feedback UI, call `UBugSplatFeedback::PostFeedback` directly. It reads Database, Application, and Version from your plugin settings and handles the HTTP submission, crash context attributes, and file attachments. The first argument is the group: the category the feedback is filed under, such as `Bug`, `Friction`, `Configuration`, or `Idea`. Put the specifics of one report in the description.

#### C++

```cpp
#include "BugSplatFeedback.h"

// Simple feedback
UBugSplatFeedback::PostFeedback(
    TEXT("Bug"),                                         // Group (required)
    TEXT("Nothing happens when I tap the login button"), // Description
    TArray<FString>(),                                   // Attachments
    TEXT(""),                                            // User
    TEXT(""),                                            // Email
    TEXT(""),                                            // AppKey
    TMap<FString, FString>()                             // CustomAttributes
);
```

To include file attachments, user info, and custom attributes:

```cpp
#include "BugSplatFeedback.h"

TArray<FString> Attachments;
Attachments.Add(UBugSplatFeedback::GetLogFilePath());
Attachments.Add(FPaths::ProjectSavedDir() / TEXT("screenshot.png"));

TMap<FString, FString> CustomAttributes;
CustomAttributes.Add(TEXT("Level"), TEXT("Tutorial_03"));
CustomAttributes.Add(TEXT("PlaytimeMinutes"), TEXT("42"));

UBugSplatFeedback::PostFeedback(
    TEXT("Bug"),                        // Group (required)
    TEXT("The login button is broken"), // Description
    Attachments,                        // File paths
    TEXT("Jane"),                        // User
    TEXT("jane@example.com"),           // Email
    TEXT(""),                            // AppKey
    CustomAttributes                    // Merged with crash context attributes
);
```

The full `PostFeedback` signature:

| Parameter          | Required | Description                                           |
| ------------------ | -------- | ----------------------------------------------------- |
| `Group`            | Yes      | Category the feedback is filed under, such as `Bug`   |
| `Description`      | No       | Additional details                                    |
| `Attachments`      | No       | Array of absolute file paths to attach                |
| `User`             | No       | Username of the person submitting                     |
| `Email`            | No       | Email of the person submitting                        |
| `AppKey`           | No       | Application key                                       |
| `CustomAttributes` | No       | Key-value pairs merged with crash context attributes  |

The plugin also sends the OS version and architecture, such as `macOS 27.2.1 (26B131) arm64`, which BugSplat shows as the report's Environment.

#### Handling completion (C++)

For C++ callers that need to handle success or failure (e.g., to update your own UI), use `PostFeedbackWithCallback`:

```cpp
UBugSplatFeedback::PostFeedbackWithCallback(
    TEXT("Bug"), TEXT("Details"), Attachments,
    TEXT(""), TEXT(""), TEXT(""), TMap<FString, FString>(),
    FBugSplatFeedbackComplete::CreateLambda([](bool bSuccess, int32 HttpStatusCode)
    {
        if (bSuccess) { /* show success */ }
        else { /* show error */ }
    })
);
```

#### Blueprints

Call the **Post Feedback** node from `BugSplatFeedback`. The advanced parameters (User, Email, AppKey, CustomAttributes) are collapsed by default. Expand the node to access them. Use the **Get Log File Path** node to get the path to the current Unreal Engine log file.

For the full API, see [`BugSplatFeedback.h`](https://github.com/BugSplat-Git/bugsplat-unreal/blob/main/Source/BugSplatRuntime/Public/BugSplatFeedback.h). The built-in dialog in [`BugSplatFeedbackDialog.cpp`](https://github.com/BugSplat-Git/bugsplat-unreal/blob/main/Source/BugSplatRuntime/Private/BugSplatFeedbackDialog.cpp) serves as a reference implementation.

### 🧑‍💻 Contributing

BugSplat ❤️s open source! If you feel that this package can be improved, please open an [Issue](https://github.com/BugSplat-Git/bugsplat-unreal/issues). If you have an awesome new feature you'd like to implement, we'd love to merge your [Pull Request](https://github.com/BugSplat-Git/bugsplat-unreal/pulls). You can also send us an [email](mailto:support@bugsplat.com), join us on [Discord](https://discord.gg/K4KjjRV5ve), or message us via the in-app chat on [bugsplat.com](https://bugsplat.com/).
