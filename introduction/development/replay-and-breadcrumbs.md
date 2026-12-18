# Replay and Breadcrumbs (experimental)

Watch the last 20 seconds your app showed before it crashed, with the events and log messages that led up to the crash listed beside the frames. Replay and breadcrumbs are two files an SDK can attach to a crash report:

* **Replay** is the last few seconds of screenshots, which the [Crash page](using-the-app.md#crash) plays back.
* **Breadcrumbs** are a timeline of the moments before a crash. Each entry is either an event, such as a level load or a failed request, or a log message, such as a warning in the log.

Both are off by default in every SDK that has them.

{% hint style="warning" %}
**Replay and breadcrumbs can contain personal data.** Replay takes screenshots of everything your app shows on screen, including what people type. Breadcrumbs include log messages, copied as they are, and the text and data of the events your code adds. Read [Personal data](#personal-data) before you turn either one on.
{% endhint %}

{% hint style="info" %}
Replay and breadcrumbs are experimental. The SDK settings and APIs, the `replay.bsr` and `breadcrumbs.bsb` file formats, the CLI commands, and the MCP tools described on this page may change.
{% endhint %}

## What the SDK records

The SDK keeps both on the device while your app runs, and nothing is uploaded unless a report is sent. Replay and breadcrumbs work with or without each other. When both are on, they are timed by the same clock, so each entry lines up with the frame that was on screen when it was recorded.

The pages in [Supported SDKs](#supported-sdks) list each SDK's settings, the events it records for you, and which reports carry the files.

### Replay

With the default settings, the SDK takes one screenshot a second and keeps the last 20, scaled so the longer side is at most 640 pixels and saved as JPEG. When the SDK sends a report, the frames go with the report as one file, `replay.bsr`.

### Breadcrumbs

Each entry in the breadcrumbs is one of two kinds:

* An **event** is recorded by the SDK or by your code. The SDK records events such as a map or scene load, the app losing focus, or a network failure. Your code adds events of its own for steps the log doesn't contain, such as a purchase starting.
* A **log message** is copied from your app's log, at warning level and above by default.

Each entry has a message, a category, a level (debug, info, warning, error, or fatal), and optional data. An entry that repeats the one before it is kept once with a repeat count.

The SDK keeps the latest 128 events and the latest 256 log messages apart, so a burst of log messages never pushes events out, and attaches them to a report as one file, `breadcrumbs.bsb`.

## Personal data

A replay is a series of screenshots, so it shows whatever your app had on screen: names, chat, account and payment details, and anything a person typed. Breadcrumbs include log messages copied as they are, and log messages can hold names, email addresses, IP addresses, and file paths. An event your code adds carries whatever message and data you give it.

Before you turn either feature on:

* **Pause replay on private screens.** Find the screens that show or collect personal data, and pause replay while they are open. No frames are captured while replay is paused, and the frames captured before the pause are kept.
* **Filter breadcrumbs.** Each SDK can call a function of yours before it keeps an event or a log message. Your function can change the entry or drop it.
* **Turn off log messages.** If you aren't sure what your app and its libraries log, keep events and leave log messages out.

| SDK           | Pause and resume replay | Filter breadcrumbs | Turn off log messages |
| ------------- | ----------------------- | ------------------ | --------------------- |
| Unreal Engine | `UBugSplatReplay::Pause()` and `UBugSplatReplay::Resume()`, or the `Pause BugSplat Replay` and `Resume BugSplat Replay` Blueprint nodes | Bind `FBugSplatBreadcrumbs::OnBeforeAdd` | Clear `Log Lines` in the BugSplat project settings |
| Unity         | `BugSplat.Instance.PauseReplay()` and `BugSplat.Instance.ResumeReplay()` | Set `BugSplatBreadcrumbs.BeforeAdd` | Uncheck **Capture Log Messages** on your options asset |
| Electron      | `pauseReplay()` and `resumeReplay()` | Set the `beforeAdd` option of `breadcrumbs` | Set `breadcrumbs: { automatic: { console: false } }` |

## What the Crash page shows

Open a crash report from the [Crashes](https://app.bugsplat.com/v2/crashes) page. A report that carries a replay has a **Replay** card on the **Overview** tab of the [Crash page](using-the-app.md#crash). The card holds the player, with the breadcrumbs list beside it.

Times in the card count back from the end of the recording: the last frame or the last breadcrumbs entry, whichever is later.

{% hint style="info" %}
A crash report from Unreal Engine shows its replay and breadcrumbs after the report has been processed. If a report you just sent has no **Replay** card, open the report again a little later.
{% endhint %}

### The Replay card

The player opens on the last frame, the moment just before the crash. Under the frame are buttons for **Previous frame**, **Play**, and **Next frame**, a scrubber, the frame's time before the end of the recording (for example `−4 s`), the frame's position (for example `16 / 20`), and an **Expand** button that opens a larger player.

Frames play at the pace the SDK recorded them. When two frames are far apart, for example because the app was suspended, the player waits five frame intervals at most.

Click the frame, and you can control the player from the keyboard:

| Key                     | Action                         |
| ----------------------- | ------------------------------ |
| Space or K              | Play or pause                  |
| Left Arrow, Right Arrow | Step back or forward one frame |
| Home, End               | Go to the first or last frame  |
| Escape                  | Close the expanded player      |

The card's header shows how many frames the recording has, and a **Download recording** menu with two choices:

| Choice                     | What you get |
| -------------------------- | ------------ |
| **Offline player (.html)** | One HTML page that holds the recording and its breadcrumbs, and plays without a network connection |
| **Frames as JPEGs (.zip)** | Each frame as a JPEG file, and a `frames.json` file that lists the frames and their times |

### The Breadcrumbs list

Each row is one event or log message, oldest first, with its time before the end of the recording, its level, its category, and its message. A row can also show:

* `×3` when the same entry was recorded three times in a row.
* `cut` when the SDK shortened the entry to fit.
* An arrow, when the entry has data or a long message. Click the arrow to see the full message and the data.

Two buttons above the list, **Events** and **Logs**, show or hide each kind of entry. Each button shows how many entries of its kind the report has.

As the replay plays, the list highlights the latest entry at the frame on screen. Click a row to move the replay to that moment: the player shows the first frame captured at or after the entry.

A report that has breadcrumbs and no replay gets a **Breadcrumbs** card with the list at full width. A report that has a replay and no breadcrumbs shows the player, with a note that breadcrumbs added with the SDK would appear beside it.

## Read them with the BugSplat CLI

The [BugSplat CLI](web-services/bugsplat-cli.md) has two experimental commands for a crash's replay and breadcrumbs. Each takes a crash id, downloads the crash report, and reads the file from it.

`bugsplat reports replay` saves the replay as a page that plays offline, or as its frames:

```bash
bugsplat reports replay 42                                # writes crash-42-replay.html
bugsplat reports replay 42 --format frames                # writes crash-42-replay/ with frame-NNN-<time>.jpg files and frames.json
bugsplat reports replay --file report.zip -o replay.html  # reads a crash report archive (.zip) or a replay.bsr on disk
```

The page uses the same player as **Download recording** on the Crash page, without the breadcrumbs list, and makes no network requests. The command replaces an existing page or folder of frames only when you pass `--force`. With `--json`, the command also prints the number of frames and the times of the first and last frame.

`bugsplat reports breadcrumbs` prints the events and log messages, oldest first, one line per entry:

```bash
bugsplat reports breadcrumbs 42                      # time before the end, level, kind, category, message, repeat count, data
bugsplat reports breadcrumbs 42 --format json        # the entries as JSON
bugsplat reports breadcrumbs --file breadcrumbs.bsb  # reads a breadcrumbs.bsb or a crash report archive (.zip) on disk
```

Times are seconds before the end of the session: the latest entry, or the last frame of the replay when the report has one and it is later. The kind column says `event` or `log`. A summary line goes to stderr, so you can pipe the entries on their own.

## Read them through the MCP server

An AI assistant connected to our [MCP server](web-services/mcp-server/README.md) can read a crash's replay and breadcrumbs too. These additions are experimental.

* [`get-report`](web-services/mcp-server/tools.md#get-report) adds a **Replay** line when the report has a replay: the number of frames, the time they cover, and a link to the Crash page, where the replay plays.
* `get-report` adds a **Breadcrumbs** section when the report has breadcrumbs: up to 50 of the latest events and log messages, oldest first, each with its seconds before the end of the session, level, kind, category, message, and data. `(x3)` after an entry means the entry was recorded three times in a row.
* [`get-report-replay`](web-services/mcp-server/tools.md#get-report-replay) returns the replay's frames as JPEG images, oldest first, so your assistant can look at what was on screen. Frames come a page at a time, and the `start` argument is the index of the first frame to return.

In an assistant that shows MCP Apps views, such as Claude or ChatGPT, `get-report` can also show the report in the conversation, with the replay and its breadcrumbs side by side.

## Supported SDKs

| SDK | Replay | Breadcrumbs | Notes | Setup |
| --- | ------ | ----------- | ----- | ----- |
| BugSplat Unreal Engine plugin | Yes | Yes | Attached to reports from Windows, macOS, Linux, and Android. The engine version each platform needs is on the setup page. Reports from iOS don't carry the files. | [Unreal Replay and Breadcrumbs](../../sdks/game-development/unreal-engine/replay-and-breadcrumbs.md) |
| BugSplat Unity SDK | Yes | Yes | Replay runs on player targets that support asynchronous GPU readback, which leaves out WebGL. Breadcrumbs work on every platform. | [Unity Replay and Breadcrumbs](../../sdks/game-development/unity/replay-and-breadcrumbs.md) |
| BugSplat Electron SDK | Yes | Yes | Replay takes screenshots of the focused window. With replay or breadcrumbs on, a native crash of the main process is reported the next time the app starts. | [Replay](../../sdks/desktop/electron.md#replay) and [Breadcrumbs](../../sdks/desktop/electron.md#breadcrumbs) |
