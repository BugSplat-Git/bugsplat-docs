# Unity Replay and Breadcrumbs (experimental)

The BugSplat Unity SDK can attach two files to a report that show what happened before a crash:

* **Replay** shows what was on screen in the seconds before a crash, as low frame rate screenshots.
* **Breadcrumbs** are a timeline of the moments before a crash. Each entry is either an event, recorded by the SDK or by your code, or a log message copied from Unity's log.

Both are off by default. Nothing is uploaded unless a report is sent. Neither needs the other, and the two share one clock and one session id, so a report's breadcrumbs line up with its frames.

{% hint style="warning" %}
**Replay and breadcrumbs can contain personal data.** Replay takes screenshots of everything on the screen. Breadcrumbs include Unity log warnings and errors, from your code and from the packages you use, and the text and data of the events your code adds. Read [Pause replay on private screens](#pause-replay-on-private-screens) and [Change or drop entries](#change-or-drop-entries) before you turn either one on.
{% endhint %}

{% hint style="info" %}
Replay and breadcrumbs are experimental: their APIs and file formats may change in a later release.
{% endhint %}

[Replay and Breadcrumbs](../../../introduction/development/replay-and-breadcrumbs.md) shows where both appear on the Crash page, and how to read them with the BugSplat CLI and the MCP server.

## Replay

Replay takes screenshots of everything on the screen, including personal data a player types or your game shows. Pause it on every screen that can show any.

While the game runs, the SDK keeps the last 20 seconds as low frame rate screenshots in memory: one frame a second, scaled so the long edge is at most 640 pixels, saved as JPEG at quality 60. When a report is sent, the frames go with it as one file, `replay.bsr`. Replay is not a recording of the whole session.

### Turn replay on

Check **Capture Replay** on your `BugSplatOptions` asset.

Replay starts with clients created by `BugSplat.Initialize` or **Initialize Automatically**. A `BugSplat` constructed in code doesn't start replay.

### Pause replay on private screens

Pause capture while a screen shows chat, account details, or payment details. Nothing is captured while replay is paused, and the frames already captured are kept:

```csharp
void OnEnable() => BugSplat.Instance?.PauseReplay();
void OnDisable() => BugSplat.Instance?.ResumeReplay();
```

### Replay options

Change these options on your `BugSplatOptions` asset if the defaults don't suit your game:

| Option                      | Default | Range      | Description |
| --------------------------- | ------- | ---------- | ----------- |
| **Replay Interval Ms**      | `1000`  | 100 and up | Milliseconds between replay frames. |
| **Replay Frame Count**      | `20`    | 1 to 120   | How many replay frames to keep. |
| **Replay Slot Capacity KB** | `96`    | 4 to 1024  | Room for one frame, in KiB. A frame that doesn't fit is encoded again at lower quality, and skipped if it still doesn't fit. |
| **Replay Max Size**         | `640`   |            | Longest edge of a replay frame, in pixels. |

The frames take frame count times slot capacity of memory, about 1.9 MB with the defaults, allocated once at startup. Frame count times slot capacity stays under 16 MiB, so fewer frames are kept when it wouldn't.

The [Options Reference](api.md#replay-options) lists the field name of every replay and breadcrumb option, for projects that set options from code.

### How replay captures frames

Frames are captured at the end of a frame, scaled on the GPU, and read back with `AsyncGPUReadback`. JPEG encoding runs on a background thread.

Replay runs on any player target that supports asynchronous GPU readback, and in play mode in the editor. On WebGL, in batch mode, and on devices without asynchronous GPU readback, replay turns itself off and writes one line to the log.

### Which reports carry the replay

| Report | Frames attached |
| ------ | --------------- |
| C# exceptions and `Post(exception)` | Yes, copied from memory when the report is sent |
| Windows native crashes and hangs | Yes, read when the crash happens. Takes one of the native reporter's 24 attachments; when `Player.log` and your own files use all 24, native reports go without frames and a warning says so |
| macOS and iOS native crashes and fatal hangs | Yes, the crashed run's frames, read when the report is prepared at the next launch |
| Android native crashes, Android 8 to 11 | Yes, read when the crash happens |
| Android native crashes, Android 12 and later | Yes, the crashed run's frames, read at the next launch |
| Android ANRs, `PostFeedback`, `Post(FileInfo minidump)` | No |

On macOS and iOS, the replay is attached whole. Only log files attached with `AttachNativeLogFile`, including `Player.log`, are truncated to their last 10 MB.

### The replay file

Native crash reporters read a file, so when one is on, the SDK also keeps `replay.bsr` in `Application.persistentDataPath` up to date: each new frame is written into its place in that one file. With no native crash reporter, nothing is written to disk.

On Android the file is in a `BugSplatReplayA` or `BugSplatReplayB` folder in that directory, taking turns between runs, because a native crash can be uploaded at the next launch, and the crashed run's file must still be there to read.

At startup, once the native crash reporter has had the previous run's file, the SDK replaces it with an empty one, so a report from this run never carries frames from an earlier one:

* On Windows and Android 8 to 11, the file is replaced straight away, because those reporters read the file at crash time.
* On macOS and iOS, the file is also replaced straight away, because the reporter reads a pending report's attachments while the SDK initializes.
* On Android 12 and later, the previous run's report is prepared on a background thread after launch, so each run writes the folder the previous run didn't, and the crashed run's file is left alone. The file can't be moved aside at startup: bugsplat-android saves each run's attachment paths and, at the next launch, reads the crashed run's files from those paths, so the crashed run's file has to stay where that run registered it.

With replay off, the SDK deletes a `replay.bsr` that an earlier run left there, so a later report can't carry it. The SDK checks the start of the file first, and leaves alone a file with that name that it didn't write.

* On macOS and iOS, the deletion waits for a run with native crash reporting on, because the file may belong to a crash that hasn't been uploaded yet.
* On Android, the file stays until a run with replay on replaces it, and only a report from the run that wrote the file can attach it.

## Breadcrumbs

Breadcrumbs can contain personal data. Unity log warnings and errors, from your code and from the packages you use, go with every report unless you turn off **Capture Log Messages**. `BugSplatBreadcrumbs.BeforeAdd` can remove private text; see [Change or drop entries](#change-or-drop-entries).

Breadcrumbs are a timeline of the moments before a crash. Each entry is either an event, recorded by the SDK or by your code, or a log message copied from Unity's log. With breadcrumbs on, the SDK keeps the most recent entries in memory, and sends them with each report as one file, `breadcrumbs.bsb`.

### Turn breadcrumbs on

Check **Capture Breadcrumbs** on your `BugSplatOptions` asset, or call `BugSplat.Initialize(o => o.CaptureBreadcrumbs = true)` if you [initialize BugSplat yourself](api.md#initialization).

While breadcrumbs are off, nothing is captured or attached, and their memory isn't allocated. A `BugSplat` constructed in code doesn't capture or attach breadcrumbs. Every client in the process shares the breadcrumbs, and the client from `BugSplat.Initialize` decides whether they are on and what is captured.

### Automatic events

With **Capture Breadcrumbs** on, the SDK records these events for you. Each has a checkbox on your `BugSplatOptions` asset, and each is on by default:

| Option | Events |
| ------ | ------ |
| **Breadcrumbs For Scene Changes** | Scene loaded, scene unloaded, active scene changed |
| **Breadcrumbs For Lifecycle** | Focus gained and lost, paused and resumed, quitting |
| **Breadcrumbs For Low Memory** | Low memory warnings |
| **Breadcrumbs For Screen Changes** | Resolution, full screen mode, and orientation changes |
| **Breadcrumbs For Slow Frames** | A frame longer than **Slow Frame Threshold Ms** (500 by default, 50 at least), at most one every 5 seconds |
| **Breadcrumbs For Reachability** | Network reachability changes |
| **Breadcrumbs For Reports** | Each C# exception report the SDK sends: the exception's type, and its message too if your code sent it with `Post` |

### Log messages

The SDK also copies messages from Unity's log, from your code and from the packages you use. **Capture Log Messages** turns them on and off, and **Minimum Log Level** sets the lowest level kept, `Warning` by default.

Log messages are kept apart from events, so a burst of log messages never pushes events out. With **Capture Log Messages** off, events are still kept.

### Add your own events

For steps your log doesn't contain, add your own events from any thread:

```csharp
BugSplatBreadcrumbs.Add("Opened inventory");
BugSplatBreadcrumbs.Add("Purchase started", "store", BugSplatBreadcrumbLevel.Info,
    new Dictionary<string, string> { { "sku", "gems_100" } });
```

Each entry has a message, a category, a level (`Debug`, `Info`, `Warning`, `Error`, or `Fatal`), and optional string data.

`BugSplatBreadcrumbs.Add` does nothing while breadcrumbs are off, which includes the time before the SDK initializes, so the calls can stay in your code. When the same entry is added several times in a row, it is stored once with a count and the time of the last one, so a message logged every frame does not push the others out.

### Change or drop entries

To change or drop an event or log message before it is stored, for example to remove private text, set `BugSplatBreadcrumbs.BeforeAdd`. The filter sees both kinds of entry, and `IsLogLine` says which kind it has. Return `false` to drop the entry; a filter that throws drops the entry too. The filter runs on the thread that added the event or logged the message, which for log messages can be any thread:

```csharp
BugSplatBreadcrumbs.BeforeAdd = entry =>
{
    if (entry.IsLogLine && entry.Message.Contains("password")) return false;
    if (entry.Category == "store") entry.Data = null;
    return true;
};
```

### Memory and cost

The SDK keeps the latest 128 events and the latest 256 log messages. Each one has an entry of 2,048 bytes, so the memory is about 790 KB, allocated once. A message too long for its entry is cut, and data that doesn't fit is left out.

Adding an event or capturing a log message takes a few microseconds, and allocates no memory unless `BeforeAdd` is set.

### Which reports carry breadcrumbs

| Report | Breadcrumbs attached |
| ------ | -------------------- |
| C# exceptions, `Post(exception)`, and `PostFeedback` | Yes, copied from memory when the report is sent |
| Windows native crashes and hangs | Yes, read when the crash happens. Takes one of the native reporter's 24 attachments |
| macOS and iOS native crashes and fatal hangs | Yes, the crashed run's breadcrumbs, read when the report is prepared at the next launch |
| Android native crashes | Yes. On Android 12 and later, the crashed run's breadcrumbs are read at the next launch |
| WebGL exceptions and WebAssembly crashes | Yes |
| Android ANRs, `Post(FileInfo minidump)` | No |

### The breadcrumbs file

Native crash reporters read a file, so when one is on, the SDK keeps `breadcrumbs.bsb` in the same directory as [the replay file](#the-replay-file), and keeps it up to date the same way.

On Android the file alternates between `BugSplatBreadcrumbsA` and `BugSplatBreadcrumbsB` folders from run to run, the way replay does. Alternating keeps the crashed run's file at the path that run registered, which is where bugsplat-android reads it at the next launch. [The replay file](#the-replay-file) explains why the file isn't moved aside.

The file is mapped into memory, so adding an event does not write to disk. Where the file can't be mapped, a background thread writes it, and a native crash report can miss the entries added just before the crash.

With breadcrumbs off, the SDK deletes a `breadcrumbs.bsb` that an earlier run left there, under the same rules as for [the replay file](#the-replay-file).

## For add-on packages

A package that reports crashes another way can attach the same frames and breadcrumbs.

| Member | What it gives you |
| ------ | ----------------- |
| `bugsplat.ReplayBuffer` and `bugsplat.ReplayBufferSize` | The frames as one `replay.bsr` blob in native memory that never moves and is never freed while the process runs. A crash handler can copy it raw at any time, even mid-write: a slot written during the copy fails its checksum, which covers its sequence number and capture time as well as the image, so that frame is dropped and never played out of place. |
| `bugsplat.GetReplaySnapshot()` | A copy of the blob, ready to attach as `replay.bsr`. The copy is taken between writes and loses no frame. |
| `bugsplat.ReplayFilePath` | The file native crash reports attach, or null when there is none. |
| `BugSplat.ReplayDirectoryOverride` | Set before the SDK initializes to keep that file in a different writable directory. |
| `bugsplat.BreadcrumbsBuffer` and `bugsplat.BreadcrumbsBufferSize` | The breadcrumbs as one blob in native memory that never moves and is never freed while the process runs. A crash handler can copy it raw at any time; an entry torn by a write in progress fails its checksum and is skipped. |
| `bugsplat.GetBreadcrumbsSnapshot()` | A copy of the blob, ready to attach as `breadcrumbs.bsb`. |
| `bugsplat.BreadcrumbsFilePath` | The file native crash reports attach, or null when there is none. |
| `BugSplat.BreadcrumbsDirectoryOverride` | Set before the SDK initializes to keep that file in a different writable directory. |
