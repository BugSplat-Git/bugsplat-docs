# Unreal Replay and Breadcrumbs (experimental)

The BugSplat [Unreal Engine plugin](unreal-engine-plugin.md) can attach two files to a crash report that show what happened before the crash:

* **Replay** is the last few seconds of screenshots, so you can see what was on screen before the crash.
* **Breadcrumbs** are one timeline of what happened before the crash: events the plugin records on its own, your game's log warnings and errors, and breadcrumbs your code adds.

Both are off by default. Nothing is uploaded unless a crash report is sent. Breadcrumbs work with or without replay, and the two are timed by the same clock, so breadcrumbs and replay frames line up.

{% hint style="warning" %}
**Replay and breadcrumbs can contain personal data.** Replay takes screenshots of everything your game shows on screen. Breadcrumbs copy log messages, network errors, and ensure messages as they are. Read [Pause replay on private screens](#pause-replay-on-private-screens) and [Change or drop breadcrumbs](#change-or-drop-breadcrumbs) before you turn either one on.
{% endhint %}

{% hint style="info" %}
Replay and breadcrumbs are experimental: their settings, API, and file formats may change.
{% endhint %}

[Replay and Breadcrumbs](../../../introduction/development/replay-and-breadcrumbs.md) shows where both appear on the Crash page, and how to read them with the BugSplat CLI and the MCP server.

## Replay

Replay takes screenshots of everything your game shows on screen. That includes personal data a player types, and any names, chat, account details, or payment details the game displays.

While the game runs, the plugin keeps a small ring of low frame rate JPEG screenshots in memory. All frames travel in one attachment, `replay.bsr`, so the replay adds at most one file to a report however many frames you keep.

### Turn replay on

Select `Enable Replay` in the `Replay (Experimental)` section of the BugSplat project settings.

Before you turn replay on, find the screens that show personal data, and pause replay while they are open.

### Pause replay on private screens

Pause capture while your game shows screens you don't want in crash reports, such as chat, account details, or payment details, and resume it afterwards. Frames captured before the pause are kept.

From Blueprint, use the `Pause BugSplat Replay` and `Resume BugSplat Replay` nodes. From C++, add `BugSplatReplay` to your module's dependencies and call:

```cpp
#include "BugSplatReplay.h"

UBugSplatReplay::Pause();
UBugSplatReplay::Resume();
```

### Replay settings

The defaults keep 20 frames, one per second, scaled so the long edge is at most 640 px, at JPEG quality 60. Each frame has 96 KiB reserved, which comes to about 1.9 MiB in total. You can change each value in the `Replay (Experimental)` section:

| Setting                 | Default | Range         | What it sets |
| ----------------------- | ------- | ------------- | ------------ |
| `Frame Interval (ms)`   | 1000    | 100 to 60,000 | Milliseconds between frames |
| `Frames Kept`           | 20      | 1 to 120      | Number of frames in the replay buffer |
| `Frame Slot Size (KiB)` | 96      | 4 to 1024     | Space reserved for each JPEG frame |
| `Max Frame Size (px)`   | 640     | 64 to 4096    | Frames are scaled down so their long edge is at most this many pixels |
| `JPEG Quality`          | 60      | 1 to 100      | JPEG quality of the frames |

A frame larger than its slot is re-encoded once at lower quality, and dropped if it still doesn't fit. The buffer is capped at 16 MiB, so fewer frames are kept when `Frames Kept` times `Frame Slot Size (KiB)` is larger.

### How replay captures frames

Capture reads the back buffer back from the GPU asynchronously and encodes on a background thread, so it does not stall the game thread or the render thread. The recorder runs on any target where the engine can read back the viewport.

Replay doesn't record in the editor, or while HDR output is enabled.

### Replay on ensures

By default the replay is added to crash reports only, and reports for non-fatal [ensures](unreal-assert-check-and-ensure-reporting.md) go without it. Select `Include On Ensures` in the `Replay (Experimental)` section to add the replay to ensure reports too, at most once every 30 seconds. Writing the replay briefly blocks the thread that hit the ensure.

`Include On Ensures` applies to Unreal Engine 5.8 and newer. On Windows with Unreal Engine 5.6 and 5.7, the engine moves the replay file into ensure reports itself, as described in [How replay and breadcrumbs reach the crash report](#how-replay-and-breadcrumbs-reach-the-crash-report). When the engine announces an ensure report, the plugin brings the replay file up to date, then writes to neither the replay file nor the breadcrumb file until the engine has taken it or 10 seconds have passed.

## Breadcrumbs

Breadcrumbs can contain personal data. Log messages, network errors, and ensure messages are copied as they are, and they can include player names, IP addresses, or file paths.

Breadcrumbs are one timeline of what happened before the crash: events the plugin records on its own, your game's log warnings and errors (added with category `log`), and breadcrumbs your code adds.

With breadcrumbs on, the plugin keeps the latest 256 breadcrumbs in a fixed 512 KiB buffer in memory, and adds the buffer to crash reports as one attachment, `breadcrumbs.bsb`.

Where the breadcrumb file is memory-mapped, the buffer moves into the file and the memory it used before stays allocated, so breadcrumbs use about 1 MiB. The plugin maps the file on Android with Unreal Engine 5.6 and newer.

### Turn breadcrumbs on

Select `Enable Breadcrumbs` in the `Breadcrumbs (Experimental)` section of the BugSplat project settings.

Before you turn breadcrumbs on, check what your game logs at warning level and above. To leave log messages out, clear `Log Lines`. To change or drop single breadcrumbs, bind `OnBeforeAdd`, as described in [Change or drop breadcrumbs](#change-or-drop-breadcrumbs).

### Automatic breadcrumbs

With breadcrumbs on, the plugin adds these breadcrumbs for you. Each source has its own setting in the `Breadcrumbs (Experimental)` section:

| Setting                 | Breadcrumbs the plugin adds | Default |
| ----------------------- | --------------------------- | ------- |
| `Map Changes`           | Map loads, streaming levels added or removed, and game state class changes | On |
| `Application Lifecycle` | Focus and background changes | On |
| `Memory Warnings`       | Memory warnings on iOS and Android | On |
| `Long Frames`           | Frames longer than `Long Frame Threshold (ms)`, which is 500 ms by default, at most once every 10 seconds | On |
| `Network Failures`      | Network and travel failures | On |
| `Ensures`               | Failed ensures | On |
| `Console Commands`      | Commands entered in the in-game console | Off, because commands can contain personal data |
| `Log Lines`             | Log messages at or above `Minimum Log Level`, which is `Warning` by default. Each one is a breadcrumb in the `log` category, with the message's log category, such as `LogShaders`, in its data as `channel` | On |

### Add your own breadcrumbs

For steps your log doesn't contain, add your own breadcrumbs from Blueprint with the `Add Breadcrumb` node, or from C++ after adding `BugSplatBreadcrumbs` to your module's dependencies:

```cpp
#include "BugSplatBreadcrumbs.h"

FBugSplatBreadcrumbs::Add(TEXT("Purchase started"));
FBugSplatBreadcrumbs::Add(TEXT("Purchase started"), TEXT("store"), EBugSplatBreadcrumbLevel::Info, { { TEXT("sku"), TEXT("gems_100") } });
```

The second call sets a category, a level (`Debug`, `Info`, `Warning`, `Error`, or `Fatal`), and extra data as key and value pairs.

You can call `Add` from any thread. While breadcrumbs are off, `Add` and the Blueprint node do nothing, so you can leave the calls in your game. A breadcrumb that is the same as the one before it, a repeated log message included, is kept once with a repeat count.

### Change or drop breadcrumbs

To change or drop breadcrumbs before they are kept, for example to remove personal data, bind `FBugSplatBreadcrumbs::OnBeforeAdd` once at startup. The handler receives every breadcrumb, including the automatic ones and messages from the log. A message from the log has the `Category` `log`, and its log category in `Data["channel"]`. The handler can change the breadcrumb, and returns `false` to drop it.

Log messages reach the handler on whichever thread logged them, so keep the handler thread-safe and quick.

### Breadcrumbs on ensures

On Unreal Engine 5.8 and newer, breadcrumbs are added to ensure reports at most once every 30 seconds. Clear `Include On Ensures` in the `Breadcrumbs (Experimental)` section to turn that off.

On Windows with Unreal Engine 5.6 and 5.7, the engine adds the breadcrumb file to every ensure report, and `Include On Ensures` has no effect.

## How replay and breadcrumbs reach the crash report

Replay and breadcrumbs reach crash reports the same way. The route depends on the platform and the engine version:

| Platform | How replay and breadcrumbs reach the crash report |
| -------- | ------------------------------------------------- |
| Windows, macOS, and Linux, Unreal Engine 5.8 and newer | Written from memory into the report when the crash is handled. Nothing is written to disk while the game runs. |
| Windows, Unreal Engine 5.6 and 5.7 | One file each per process in `Saved/BugSplat/Replay/Process/<process id>` and `Saved/BugSplat/Breadcrumbs/Process/<process id>`, updated in place and moved into the report at crash time. The replay file is updated after every frame. The breadcrumb file is updated by a background thread about 50 ms after each change, and written out in full when the engine starts handling a crash or an ensure, before it collects the file. The engine also moves these files into ensure reports. The plugin stops writing to them until the engine has taken them or 10 seconds have passed, and writes fresh copies afterwards. Folders left by processes that have exited are removed at the next launch. |
| Android | One file each in a folder for each run, in the app's private storage, attached by the BugSplat Android SDK. They don't depend on Unreal's storage settings. On Android 12 and later, a native crash is sent at the next launch with the files of the run that crashed, and the files of the last five runs are kept so a report that failed to send can be tried again. On Android 8–11, crashes are sent at crash time, and an earlier run's folder is removed at the next launch. On Unreal Engine 5.6 and newer the breadcrumbs live in a memory-mapped file, so the file is current after every breadcrumb; on older versions it is updated by a background thread about 50 ms after each change. |
| iOS | One file each in `Saved/BugSplat/Sessions/<session id>`, a folder for each run. Crash reports and fatal hang reports are sent at the next launch and carry the files of the run that crashed or hung. A file is attached only while its feature is on in the build that sends the report. An earlier run's folder is removed at the next launch. The report also carries the log of that run: the engine's newest backup log, attached only when it contains the line the plugin wrote for that run. Otherwise the report has no log. Ensures are not reported on iOS. |

On older engine versions the replay and breadcrumbs are recorded but not attached, because those versions don't let a plugin add a file to the crash report folder.

## Custom crash handling

If your game handles crashes itself, you can copy the replay and the breadcrumbs into your own reports.

### Replay buffer

`FBugSplatReplayModule` in the `BugSplatReplay` module exposes the replay buffer:

| Function | What it does |
| -------- | ------------ |
| `GetReplayBuffer`, `GetReplayBufferSize` | Return the replay buffer. The buffer stays at a fixed address for the life of the process, and can be copied as is into a report as `replay.bsr`. |
| `StopForCrash` | Stops capture. Call it before you copy the buffer. |
| `EnableReplayFile` | For a handler that can only attach files: keeps one copy of the buffer on disk and returns its path. |
| `SetDirectory` | Chooses the directory `EnableReplayFile` writes to. |

### Breadcrumb buffer

`FBugSplatBreadcrumbs` has the matching functions:

| Function | What it does |
| -------- | ------------ |
| `GetBuffer`, `GetBufferSize` | Return the breadcrumb buffer. The buffer is never freed, and can be copied as is into a report as `breadcrumbs.bsb`. `EnableFile` can move the buffer once, into the file, so call `GetBuffer` when you copy, and don't keep the pointer. |
| `EnableFile` | For a handler that can only attach files: keeps one copy of the buffer on disk and returns its path. |
| `SetDirectory` | Chooses the directory `EnableFile` writes to. |
| `FlushFile` | Brings the file up to date. Call it from your crash handler where the file isn't memory-mapped. The plugin then leaves the file alone until it has been moved away or 10 seconds have passed, so your handler can collect it. |

On Unreal Engine 5.6 and newer, except on Windows, the file from `EnableFile` is memory-mapped and always current. The memory the buffer used before it moved into the mapping stays allocated, because a crash handler may still hold its address, so breadcrumbs then use about twice `GetBufferSize`, or about 1 MiB. Elsewhere the file trails the buffer by about 50 ms, until you call `FlushFile`.

Every breadcrumb helper respects `Enable Breadcrumbs`, even when called before the plugin's modules have started.
