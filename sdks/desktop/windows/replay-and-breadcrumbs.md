# Windows Replay and Breadcrumbs (experimental)

BugSplat for Windows can attach two files to a report that show what happened before it:

* **Breadcrumbs** are one timeline of what happened before the report. Your code adds each breadcrumb.
* **Replay** is the last frames your application showed. Your application captures the frames and passes them to BugSplat.

Both are off by default, and they work with or without each other. Create one `BugSplat` object and keep it for as long as your application runs: both belong to that object. BugSplat keeps them in memory, writes nothing to disk while your application runs, and uploads nothing unless a report is sent. They go with crash reports, hang reports, XML reports, and feedback.

{% hint style="warning" %}
**Breadcrumbs and replay can contain personal data.** Breadcrumbs are copied as they are, including any log messages you add. Frames show whatever your application captured. Read [Keep personal data out](#keep-personal-data-out) before you turn either one on.
{% endhint %}

{% hint style="info" %}
Breadcrumbs and replay are experimental: their API and file formats may change.
{% endhint %}

[Replay and Breadcrumbs](../../../introduction/development/replay-and-breadcrumbs.md) shows where both appear on the Crash page, and how to read them with the BugSplat CLI and the MCP server.

The examples on this page use an initialized `BugSplat` object named `bugsplat`. [BugSplat for Windows (C++)](README.md#integration) explains how to create one.

## Breadcrumbs

Turn breadcrumbs on once, after you create the `BugSplat` object, then add them from any thread:

```cpp
bugsplat.SetBreadcrumbs(true);

bugsplat.AddBreadcrumb(L"Opened inventory");
bugsplat.AddBreadcrumb(L"store", BugSplatBreadcrumbLevel::Warning, L"Purchase failed", L"{\"sku\":\"gems_100\"}");
```

The short form adds a breadcrumb at the info level. The long form takes these arguments:

| Argument   | What it is |
| ---------- | ---------- |
| `category` | A name of your choice that groups related breadcrumbs, such as `store` or `ui`. At most 64 bytes of UTF-8. |
| `level`    | `BugSplatBreadcrumbLevel::Debug`, `Info`, `Warning`, `Error`, or `Fatal`. |
| `message`  | What happened. |
| `dataJson` | Optional. A JSON object whose values are strings, numbers, or booleans. |

`AddBreadcrumb` returns `false` when breadcrumbs are off, the message is null, the level is unknown, or `dataJson` isn't a JSON object.

### Add your log messages

BugSplat doesn't read your application's log. To see log messages in the same timeline, add them from your logging code with the category `log`:

```cpp
bugsplat.AddBreadcrumb(L"log", BugSplatBreadcrumbLevel::Error, L"Device lost");
```

Consider adding only warnings and errors, so that routine messages don't push out the breadcrumbs you need.

### Limits

* BugSplat keeps the latest 256 breadcrumbs, which takes about 512 KiB of memory. To keep a different number, up to 2,047, pass it as the second argument: `bugsplat.SetBreadcrumbs(true, 500)`.
* A breadcrumb holds a little under 2 KB of text. A longer message is cut, and data that doesn't fit is left out.
* A breadcrumb that repeats the one before it is kept once with a repeat count.
* `SetBreadcrumbs(false)` turns breadcrumbs off and discards the ones already added.

## Replay

BugSplat never captures the screen. Your application reads back each frame, encodes it as JPEG, and passes it to BugSplat, which keeps the latest frames and attaches them to each report.

Start a recording once, then add a frame about once a second:

```cpp
bugsplat.ReplayBegin();

// Each time you capture a frame:
long long capturedAt = BugSplat::SessionClockUs();
// Read back the frame and encode it as JPEG, then:
bugsplat.ReplayAddFrame(jpeg.data(), jpeg.size(), width, height, capturedAt);
```

Read `SessionClockUs()` at the moment you capture the frame, before you encode it. Breadcrumbs use the same clock, so the two line up on the Crash page. If you leave the time out, BugSplat uses the time of the call.

Reading back and encoding a frame takes time, so do it away from your render and UI threads.

`ReplayBegin` takes optional arguments, in this order. Pass `0` for a default.

| Argument                | Default | Range |
| ----------------------- | ------- | ----- |
| `slotCount`             | 20 frames | 1 to 120 |
| `slotCapacity`          | 98,304 bytes (96 KiB) for each frame | 4 KiB to 1 MiB, in multiples of 64 bytes |
| `intervalMs`            | 1,000 ms between frames | Set it to match how often you add frames |
| `maxWidth`, `maxHeight` | Unknown | The largest size of the frames you add, in pixels |

The defaults take about 1.9 MiB of memory. All the frames together can take at most 16 MiB.

`ReplayAddFrame` returns `false` when there is no recording, or when a frame is larger than `slotCapacity`. Scale a large frame down or lower its JPEG quality and add it again, or skip it. Frames of at most 640 pixels on the longer side, at JPEG quality 60, are a good starting point: the BugSplat SDKs that capture the screen themselves use those settings.

Call `ReplayEnd` to stop recording. Reports captured after that don't carry the replay. Calling `ReplayBegin` again starts a new recording.

## Keep personal data out

* **Skip private screens.** Stop adding frames while your application shows passwords, chat, account details, or payment details. Frames added earlier stay in the recording. To drop them too, call `ReplayEnd`, and call `ReplayBegin` when the private screen closes.
* **Check messages before you add them.** BugSplat copies breadcrumbs as they are, so remove names, email addresses, and tokens in your own code first. Log messages need the most care.

## C API

`BugSplatC.h` has the same calls for applications that use the [dynamic library](README.md#dynamic-library). The calls that return an `int` return `1` on success and `0` on failure, including before `BugSplat_Init`.

| C++ | C |
| --- | --- |
| `SetBreadcrumbs` | `BugSplat_SetBreadcrumbs` |
| `AddBreadcrumb` with a message | `BugSplat_AddBreadcrumb` |
| `AddBreadcrumb` with a category, level, message, and data | `BugSplat_AddBreadcrumbEx` |
| `ReplayBegin` | `BugSplat_ReplayBegin` |
| `ReplayAddFrame` | `BugSplat_ReplayAddFrame` |
| `ReplayEnd` | `BugSplat_ReplayEnd` |
| `SessionClockUs` | `BugSplat_SessionClockUs` |

## Check that it works

Turn both on, add a few breadcrumbs and frames, and [send a test crash](README.md#verification). The report's **Overview** tab on the Crash page has a **Replay** card with the breadcrumbs beside the player. With breadcrumbs only, it has a **Breadcrumbs** card.

If a file is missing, check that at least one breadcrumb or frame was added before the crash, and that the calls returned `true`.
