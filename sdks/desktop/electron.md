# Electron

## Overview 👀

{% hint style="info" %}
Want to see a sample Electron application integrated with BugSplat? Check out the [example app](https://github.com/BugSplat-Git/bugsplat-electron/tree/main/example) that ships with `@bugsplat/electron`!
{% endhint %}

BugSplat's [`@bugsplat/electron`](https://github.com/BugSplat-Git/bugsplat-electron) package collects everything an Electron app can fail with, from a single `init()` call in the main process:

* **Native crashes** in every process (main, renderers, GPU, utility processes and native addons) as [Crashpad](https://github.com/chromium/crashpad) minidumps. BugSplat resolves Electron's own symbol files automatically.
* **JavaScript errors** in the main process and in every renderer. Renderer reports travel to the main process over IPC, so no Content Security Policy changes are required.
* **Error chains**: an error's `cause` (and an `AggregateError`'s `errors`) is posted with it from main and from renderers, and BugSplat shows each linked error as a `Caused by:` row with its own stack. See [Error Chains](../web/javascript.md#error-chains).
* **Renderer hangs**, with the JavaScript call stack that was running when the page stopped responding.
* **Experimental hang reports**, off by default: a minidump of a renderer that hangs outside JavaScript, and the JavaScript stack of a hung main process. See [Experimental hang reports](#experimental-hangs).
* **Out-of-memory crashes**, with the JavaScript stack, heap statistics and OOM location as searchable attributes (Electron 42.10.1 and later).
* **One identity everywhere**: the user, email, application key, description and attributes you set in main or in a renderer are applied to native crash keys in every process and to every JavaScript report.

`@bugsplat/electron` supports Electron 35 and later. It replaces the previous two-step integration of `electron.crashReporter` plus `BugSplatNode` from [`bugsplat/node`](../web/node.js.md) (formerly the `bugsplat-node` package); see [Upgrading](#upgrading) below if you use that today.

## Installation 🏗

Install the package:

```bash
npm i @bugsplat/electron
```

Add a `database` property with the value of your BugSplat database to `package.json`. Be sure to replace `your-bugsplat-database` with the actual value of your BugSplat database:

```json
{
    ...
    "database": "your-bugsplat-database"
}
```

## Configuration ⚙️

### Main process

Call `init` at the top level of your main script, before `app.whenReady()`:

```typescript
import { init } from '@bugsplat/electron';

const { database, name, version } = require('./package.json');

const bugsplat = init({ database, application: name, version });

bugsplat.setUser('Fred');
bugsplat.setEmail('fred@bedrock.com');
bugsplat.setAttribute('plan', 'pro');
```

`init` starts Electron's `crashReporter` with BugSplat's submit URL, hooks `uncaughtException` and `unhandledRejection`, registers BugSplat's preload script in every session, and listens for renderer hangs and process exits. It never throws, and it is safe to call once.

### Renderer

Add one line to your renderer code:

```typescript
import { init } from '@bugsplat/electron/renderer';

init();
```

If your renderer has no bundler, load the global build instead and call `BugSplatElectron.init()`:

```html
<script src="vendor/renderer.global.js"></script>
<script>
    BugSplatElectron.init();
</script>
```

Copy `node_modules/@bugsplat/electron/dist/renderer.global.js` next to your page at build time.

### Options

Everything except `database` is optional. The most commonly used options are:

```typescript
import { init } from '@bugsplat/electron';

init({
    database: 'fred',
    application: 'my-electron-app',      // defaults to app.name
    version: '1.2.3',                    // defaults to app.getVersion()
    appKey: 'en-US',                     // sent as `key` on native reports
    user: 'Fred',
    email: 'fred@bedrock.com',
    description: 'Description!',         // sent as `comments` on native reports
    attributes: { plan: 'pro' },         // searchable attributes on every report
    additionalFilePaths: ['app.log'],    // attached to main-process JS reports
    main: { exitOnUncaughtException: true },
    transport: 'net',                    // send JS reports through Electron's proxy-aware net.fetch
});
```

The [README](https://github.com/BugSplat-Git/bugsplat-electron#configuration) documents every option, including `native` (the `crashReporter.start` options), `preload`, `processGone`, `unresponsive` and `beforePost`. The two experimental hang options are described in [Experimental hang reports](#experimental-hangs).

The client returned by `init` exposes the same API in the main process and in renderers. In this list `bugsplat` is that client, and each argument stands for a value of your own:

```typescript
bugsplat.setAppKey(appKey);           // Additional metadata that can be queried via BugSplat's web application
bugsplat.setUser(user);               // The name or id of your user
bugsplat.setEmail(email);             // The email of your user
bugsplat.setDescription(description); // A description that can be overridden at post time
bugsplat.setAttribute(key, value);    // Searchable key/value attributes
bugsplat.post(error, options);        // Posts an arbitrary Error object; resolves { error, response, original }
bugsplat.postFeedback(group, options); // Posts user feedback
```

The first argument to `postFeedback` is the group: the category the report is filed under, such as `Bug`, `Friction`, `Configuration`, or `Idea`. Put the specifics of one report in `options.description`.

### Error chains

If an error has a `cause`, `@bugsplat/electron` posts the whole chain (up to 100 linked errors) from the main process and from renderers. Wrap a low-level error and rethrow it, and the handlers `init()` installs post the wrapper with its cause:

```typescript
function loadUserSettings() {
  try {
    JSON.parse('{ not valid json');
  } catch (error) {
    throw new Error('Failed to load user settings', { cause: error });
  }
}

loadUserSettings();
```

BugSplat shows `Error: Failed to load user settings` first, then a `Caused by: SyntaxError` row with its own stack frames. See [Error Chains](../web/javascript.md#error-chains) for details.

## Generate a Crash 💥

Throw an error in the main process or in a renderer:

```typescript
throw new Error('BugSplat!');
```

Generate a native crash in any process:

```typescript
process.crash();
```

## View BugSplat Crash Report

Navigate to the [Crashes](https://app.bugsplat.com/v2/crashes) page in BugSplat. You should see new crash reports for your application. Click the link in the **ID** column to see details about your crash on the [Crash](https://app.bugsplat.com/v2/crash?id=1) page:

<figure><img src="../../.gitbook/assets/image (34).png" alt=""><figcaption><p>Electron Native Crashes</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (37).png" alt=""><figcaption><p>TypeScript Error in Main Process</p></figcaption></figure>

## How it works 🔬

| Failure                                                                                            | Captured by                                                                | Arrives at BugSplat as                                          |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------- | --------------------------------------------------------------- |
| Native crash (main, renderer, GPU, utility, `.node` addon)                                         | Electron `crashReporter` (Crashpad)                                        | Minidump with native call stacks and your crash keys            |
| JavaScript error in main                                                                           | `uncaughtException` / `unhandledRejection`                                 | JavaScript report                                               |
| JavaScript error in a renderer                                                                     | `window` `error` / `unhandledrejection` → preload bridge → IPC → main      | JavaScript report with the renderer call stack, URL and title   |
| Renderer hang (UI served from a custom protocol)                                                   | `unresponsive` + `WebFrameMain.collectJavaScriptCallStack()`               | `RendererUnresponsive` report grouped by the hung JS frame      |
| Renderer hang outside JavaScript (experimental, `experimentalNativeRendererHangs`)                 | `unresponsive` + `webContents.forcefullyCrashRenderer()`                   | Minidump of the hung renderer                                   |
| Main-process hang (experimental, `experimentalMainProcessHangs`)                                   | Watchdog worker thread + `inspector` `Debugger.pause`                      | `MainProcessUnresponsive` report grouped by main's stuck JS frame |
| Renderer out of memory                                                                             | Electron ≥ 42.10.1 writes `electron.v8-oom.*` crash keys                   | Minidump with `electron.v8-oom.stack` and heap statistics       |
| Renderer/child process exit without a minidump (`abnormal-exit`, `launch-failed`, `integrity-failure`) | `render-process-gone` / `child-process-gone`                          | `RenderProcessGone` / `ChildProcessGone` report                 |

A native crash report contains native frames from the minidump; JavaScript frames come from the hang and OOM mechanisms above or from JavaScript reports. Electron does not provide a single interleaved native + JavaScript stack, so a crash inside a native addon shows the native stack only.

## Renderer setup 🖥️

* Electron's default sandbox and context isolation are fully supported. BugSplat's preload is registered automatically with `session.registerPreloadScript`; you don't need to change your own preload.
* No `connect-src` entry in your Content Security Policy is required: renderer reports are posted by the main process.
* **Hang call stacks** require the page to opt in with the `Document-Policy: include-js-call-stacks-in-crash-reports` response header. Hangs of pages without the header aren't reported, and the SDK logs a warning the first time. Pages loaded with `loadFile` (`file://`) can't set headers, so serve your UI from a custom scheme and add the header with the `withJsCallStackPolicy` helper:

```typescript
import { app, net, protocol } from 'electron';
import * as path from 'node:path';
import { pathToFileURL } from 'node:url';
import { withJsCallStackPolicy } from '@bugsplat/electron';

// Before the app is ready.
protocol.registerSchemesAsPrivileged([
    { scheme: 'app', privileges: { standard: true, secure: true, supportFetchAPI: true } },
]);

app.whenReady().then(() => {
    const root = path.join(__dirname, 'renderer');
    protocol.handle('app', async (request) => {
        const file = path.resolve(root, `.${decodeURIComponent(new URL(request.url).pathname)}`);
        const relative = path.relative(root, file);
        if (relative.startsWith('..') || path.isAbsolute(relative)) {
            return new Response('Forbidden', { status: 403 });
        }
        const response = await net.fetch(pathToFileURL(file).toString());
        return new Response(response.body, {
            status: response.status,
            headers: withJsCallStackPolicy({
                'content-type': response.headers.get('content-type') ?? 'application/octet-stream',
            }),
        });
    });
    // ...then load the UI with win.loadURL('app://bundle/index.html') instead of loadFile().
});
```

* If your renderer is built with React or Angular, keep using [@bugsplat/react](../web/react.md) or [bugsplat-ng](../web/angular.md) for component-tree errors. The renderer client is a `BugSplat` instance, so `@bugsplat/react`'s `ErrorBoundary` can reuse it via `scope={{ getClient }}`.

## Experimental hang reports 🧪 <a href="#experimental-hangs" id="experimental-hangs"></a>

Two options report hangs that the default hang reports can't see. Both are off by default:

```typescript
import { init } from '@bugsplat/electron';

init({
    database: 'fred',
    experimentalNativeRendererHangs: true, // minidump of a renderer hung outside JavaScript
    experimentalMainProcessHangs: true,    // JavaScript stack of a hung main process
});
```

### Renderer hangs outside JavaScript

A renderer can hang while no JavaScript is running, for example in a blocking native call or a deadlock. Electron can't collect a JavaScript stack then, so no hang report is sent. With `experimentalNativeRendererHangs: true`, `@bugsplat/electron` ends the hung renderer with `webContents.forcefullyCrashRenderer()`, and BugSplat receives a minidump of it:

* On macOS and Windows, the minidump's main thread shows where the renderer was stuck. On macOS, the minidump is uploaded the next time the app starts.
* On Linux, the renderer crashes on its IO thread, so the IO thread is the crashing thread and the hung main thread appears beside it.
* Mac App Store builds can't write the minidump, so the renderer is left running there.

The page goes away, as it does when the user clicks Chromium's **Exit page** button. A renderer is ended only when collecting its JavaScript stack timed out. If the stack couldn't be collected for another reason, such as a page without the `Document-Policy` header, the hang may still be in JavaScript, so the renderer keeps running.

### Main-process hangs

When the main process blocks, every window freezes and the main process can't report its own hang. With `experimentalMainProcessHangs: true`, a watchdog on a Node worker thread checks on the main process. When the main process hasn't answered for 5 seconds, the watchdog pauses it with the inspector, reads its JavaScript stack and resumes it. BugSplat receives a `MainProcessUnresponsive` report with that stack, at most one per stall and one per minute.

* **Stuck in JavaScript** (a long loop or heavy computation): the stack shows the running function.
* **Stuck in a native call** (`execSync`, synchronous `fs` calls on a slow disk, a `.node` addon): the stack is read when the call returns. A native call that never returns isn't reported.
* **Who sends the report:** if the main process recovers within a second, it sends the report like any other. Otherwise the watchdog sends it, unless you set `beforePost` or a `transport` other than `'node'`. In that case the watchdog saves the report, and the main process sends it through your `beforePost` and transport when it recovers or the next time the app starts. A saved report keeps the database, version and identity of the run that hung.
* **Sync dialogs aren't hangs:** `dialog.showMessageBoxSync()`, `showOpenDialogSync()`, `showSaveDialogSync()` and `showErrorBox()` wait for the user. Call `init` before any of your code keeps its own reference to these methods, so `@bugsplat/electron` can tell the watchdog when one is open.
* **No reports** while the inspector is listening (`--inspect`), across system sleep, or after `will-quit`.

The watchdog works from `app.asar` and in bundled apps. Until the main process stalls, it costs one idle worker thread (about 11 MB).

See the [README](https://github.com/BugSplat-Git/bugsplat-electron#readme) for the attributes these reports carry.

## Replay (experimental) 🎞️ <a href="#replay" id="replay"></a>

{% hint style="warning" %}
**Replay records everything on screen.** It takes screenshots of your app's window, so it captures any text people type, including passwords, and anything else the window shows. Replay is off by default. Call `pauseReplay()` before a screen shows passwords, payment or account details, and `resumeReplay()` after it closes, or leave replay off.
{% endhint %}

Replay is experimental: its options and the `replay.bsr` format may change in a minor release of `@bugsplat/electron`.

Replay shows what was on screen in the seconds before a crash. With `replay: true`, `@bugsplat/electron` takes a screenshot of the focused window once a second and keeps the last 20, scaled so the longer side is at most 640 pixels and saved as JPEG. Crash, error and hang reports carry them as one file, `replay.bsr`, the same format the BugSplat Unity and Unreal SDKs use, and BugSplat plays them on the Crash page. Nothing is uploaded unless a report is sent, and feedback reports never carry screenshots.

```typescript
import { init } from '@bugsplat/electron';

init({
    database: 'fred',
    replay: true,
});
```

With replay on, a main-process native crash is reported the next time the app starts. Read [Native crashes with replay or breadcrumbs](#native-crash-uploads) before you turn replay on.

### Pausing replay

Call `pauseReplay()` from the main process or from a renderer while a screen shows passwords, chat, account or payment details, and `resumeReplay()` when it closes. No screenshots are taken while replay is paused. Screenshots taken before the pause are kept and still go with the next report.

Both are methods of the client that `init()` returns. A renderer calls `init()` once, as shown in [Renderer](#renderer): keep the client that call returns. In a renderer both methods return a promise:

```typescript
import { init } from '@bugsplat/electron/renderer';

// Your renderer's one init() call, now keeping the client it returns.
const bugsplat = init();

async function signIn() {
    await bugsplat.pauseReplay();
    // ...show the sign-in form and wait for it to close...
    await bugsplat.resumeReplay();
}
```

Code elsewhere in the same renderer gets that client from `getClient()`, also exported by `@bugsplat/electron/renderer`. `getClient()` returns `null` until `init()` has run.

### Replay options

Pass an object in place of `true` to change how screenshots are taken:

```typescript
import { init } from '@bugsplat/electron';

init({
    database: 'fred',
    replay: { intervalMs: 2000, frameCount: 30 },
});
```

| Option           | Default | Description                                                                                                                                            |
| ---------------- | ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `intervalMs`     | `1000`  | Milliseconds between screenshots, from 100 to 60,000.                                                                                                  |
| `frameCount`     | `20`    | Screenshots kept, up to 120. The newest replaces the oldest.                                                                                           |
| `slotCapacityKB` | `96`    | Space for one screenshot, in KB, from 4 to 1024. A screenshot that doesn't fit is saved again at JPEG quality 30, and skipped if it still doesn't fit. |
| `maxSize`        | `640`   | Screenshots are scaled so their longer side is at most this many pixels, from 64 to 4096, and saved as JPEG at quality 60.                             |

The screenshots take frame count times slot capacity of memory, about 1.9 MB with the defaults, and the same space on disk. That total is capped at 16 MB, so fewer screenshots are kept when frame count times slot capacity would be larger.

### How screenshots are taken

The main process calls `webContents.capturePage()` on the focused window, or on the window that was focused last while the app is in the background. It skips:

* hidden and minimized windows,
* a screenshot identical to the previous one, and
* a window whose page is busy running JavaScript, so a hung page is still reported as unresponsive.

Each screenshot is scaled, saved as JPEG and written into its slot in `<userData>/bugsplat/runs/<run id>/replay/replay.bsr`, so the screenshots are on disk when the main process crashes.

### Which reports carry screenshots

* JavaScript errors in the main process and in renderers, `post()` calls, renderer hangs, main-process hangs and process-gone reports, on every platform. `beforePost` receives `replay.bsr` as an attachment and can remove it. One exception: while `@bugsplat/electron` uploads minidumps itself, the process-gone report for a `crashed` or `oom` exit carries no screenshots, because that crash's minidump carries them.
* A main-process hang report posted at the next launch carries the screenshots of the run that hung, found by that run's id.
* Native crashes (minidumps) of the main, renderer, GPU and utility processes, as described in [Native crashes with replay or breadcrumbs](#native-crash-uploads).

## Breadcrumbs (experimental) 🍞 <a href="#breadcrumbs" id="breadcrumbs"></a>

Breadcrumbs are one timeline of what happened before the crash: events `@bugsplat/electron` records on its own, your app's console warnings and errors (added with category `log`), and breadcrumbs your code adds. Breadcrumbs are experimental and off by default: their options and the `breadcrumbs.bsb` format may change in a minor release of `@bugsplat/electron`.

{% hint style="warning" %}
**Console messages can contain personal data.** They are your app's console warnings and errors, so they carry whatever your code logs: email addresses, file paths, request details. To leave them out and keep the other breadcrumbs, set `breadcrumbs: { automatic: { console: false } }`.
{% endhint %}

With `breadcrumbs: true`, `@bugsplat/electron` keeps the latest 256 breadcrumbs. The crash, error, hang and feedback reports it sends carry them as one file, `breadcrumbs.bsb`, the same format the BugSplat Unity and Unreal SDKs use. Two reports go without it, both described in [Native crashes with replay or breadcrumbs](#native-crash-uploads): the process-gone report for a crash whose minidump carries the breadcrumbs, and a minidump that names no run. Breadcrumbs work with or without replay. When both are on, breadcrumbs and screenshots share one clock, so they line up in time.

```typescript
import { addBreadcrumb, init } from '@bugsplat/electron';

init({
    database: 'fred',
    breadcrumbs: true,
});

addBreadcrumb('Opened settings', { category: 'ui', data: { tab: 'privacy' } });
```

With breadcrumbs on, a main-process native crash is reported the next time the app starts. Read [Native crashes with replay or breadcrumbs](#native-crash-uploads) before you turn breadcrumbs on.

### Adding breadcrumbs

To add a breadcrumb of your own, call `addBreadcrumb()` from the main process, before or after `init()`, or from a renderer:

```typescript
import { addBreadcrumb } from '@bugsplat/electron/renderer';

addBreadcrumb('Checkout started', { level: 'info', data: { items: 3 } });
```

* While breadcrumbs are off, `addBreadcrumb()` does nothing and throws no error, so the calls can stay in your code. Breadcrumbs added before `init()` are dropped if `init()` doesn't turn breadcrumbs on.
* `level` is `debug`, `info` (the default), `warning`, `error` or `fatal`. `data` holds strings, numbers and booleans.
* The category, message and data of one breadcrumb are kept to 2,008 bytes of UTF-8 together (a 2,048-byte slot less its 40-byte header), and the category is cut to 64 bytes. A longer message is cut at a character boundary and marked truncated, and its data is dropped.
* A breadcrumb that repeats the breadcrumb before it is counted and is not added again. A repeated console message is counted the same way.
* Renderer breadcrumbs reach the main process through the `@bugsplat/electron` preload, from pages that pass `trustSender`. With `nodeIntegration: true` and no preload, they go over `ipcRenderer` once the page has called the renderer `init()`. A page with neither way to reach the main process can't add breadcrumbs, and its calls are ignored.

### Automatic breadcrumbs <a href="#automatic-breadcrumbs" id="automatic-breadcrumbs"></a>

With breadcrumbs on, `@bugsplat/electron` adds these breadcrumbs for you. Each source has its own switch under `automatic`, and every switch is on unless you turn it off:

| Switch       | Category     | What it adds a breadcrumb for                                                                                                      |
| ------------ | ------------ | ---------------------------------------------------------------------------------------------------------------------------------- |
| `navigation` | `navigation` | Pages that fail to load.                                                                                                           |
| `window`     | `window`     | Windows created, closed, focused, blurred, full screen, unresponsive and responsive.                                               |
| `process`    | `process`    | Renderer and child processes that go away.                                                                                         |
| `lifecycle`  | `lifecycle`  | Suspend, resume, screen lock and unlock, and quit.                                                                                 |
| `network`    | `network`    | Failed requests. See [Network breadcrumbs](#network-breadcrumbs).                                                                  |
| `update`     | `update`     | Events from Electron's `autoUpdater`.                                                                                              |
| `error`      | `error`      | Each error report `@bugsplat/electron` sends.                                                                                      |
| `console`    | `log`        | Console messages from renderers and from the main process, at `logLevel` and above. `process` in the data is `renderer` or `main`. |

Clicks, typing and page changes are not recorded.

### Network breadcrumbs <a href="#network-breadcrumbs" id="network-breadcrumbs"></a>

`@bugsplat/electron` adds a breadcrumb for each request that fails: a response with status 400 or above, or a request that never gets a response. Aborted requests and successful ones are not recorded. Each breadcrumb keeps the method, the URL without credentials, query string or fragment, the status or the error message, and the API that made the request. Headers and bodies are never read.

These requests are covered:

* In the main process, `net.fetch()` and `net.request()`. `init()` wraps both, and your code gets back exactly what Electron returns. The report uploads `@bugsplat/electron` makes are not recorded.
* In a renderer, `fetch()` and `XMLHttpRequest` from pages that call `init()` from `@bugsplat/electron/renderer`. That `init()` installs the wrappers, so requests made before it are not recorded.

These requests are not covered: requests from pages that don't load the renderer entry, resource loads (images, scripts, stylesheets), Node's `http`, `https` and global `fetch` in the main process, and `session.fetch()`. A page that fails to load still shows up under `navigation`.

### Breadcrumbs options

Pass an object in place of `true` to choose what is kept:

```typescript
import { init } from '@bugsplat/electron';

init({
    database: 'fred',
    breadcrumbs: {
        logLevel: 'error',
        automatic: { network: false },
        beforeAdd: (breadcrumb) => (breadcrumb.message.includes('token') ? null : breadcrumb),
    },
});
```

| Option      | Default   | Description                                                                                                                                                             |
| ----------- | --------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `enabled`   | `true`    | `true` when you pass an options object. `false` (or `breadcrumbs: false`) keeps nothing.                                                                                |
| `automatic` | all on    | One switch per source in [Automatic breadcrumbs](#automatic-breadcrumbs).                                                                                               |
| `logLevel`  | `warning` | Lowest console level kept as a breadcrumb.                                                                                                                              |
| `beforeAdd` |           | Receives each breadcrumb and returns it, changed or not, or `null` to drop it. A console message has the category `log`. A breadcrumb is dropped if `beforeAdd` throws. |

### Removing breadcrumbs

`beforeAdd` runs once for each breadcrumb, when it is recorded. A breadcrumb added before `init()` goes through it when `init()` turns breadcrumbs on. A breadcrumb that `beforeAdd` changes or drops is changed or missing in every report, native crash reports included.

`beforePost` works on a whole report: it receives `breadcrumbs.bsb` as an attachment and can remove the file from JavaScript error, feedback, hang and process-gone reports. Native crash reports don't go through `beforePost`.

### Breadcrumbs on disk

The main process keeps breadcrumbs in memory and also writes them to a `breadcrumbs` folder in the run's directory, `<userData>/bugsplat/runs/<run id>` (see [Several instances](#several-instances)), so a main-process crash doesn't lose them. A report that the run left behind is sent at a later launch with its breadcrumbs: a main-process crash report carries every breadcrumb the run kept, and a renderer, GPU or utility process crash report carries the breadcrumbs recorded up to the crash.

## Native crashes with replay or breadcrumbs 📤 <a href="#native-crash-uploads" id="native-crash-uploads"></a>

{% hint style="warning" %}
**With replay or breadcrumbs on, a main-process native crash is reported at the next launch, not when it happens.** If the app is never opened again, that crash is never reported. Renderer, GPU and utility process crashes are still sent right away. To have Crashpad upload every native crash right away, without screenshots or breadcrumbs, leave both off, which is the default.
{% endhint %}

Electron's `crashReporter` can't attach files to a minidump, so with replay or breadcrumbs on, `@bugsplat/electron` uploads minidumps itself. This section applies while native crash reporting and its uploads are on, as they are by default. With `native: false` or `native.uploadToServer: false`, no native crash is uploaded, when it happens or at the next launch.

`@bugsplat/electron` starts `crashReporter` with `uploadToServer: false` and a crash dump folder of its own (`bugsplat-replay` inside `app.getPath('crashDumps')`). It posts each minidump to the same URL and with the same fields Crashpad would have used, with the screenshots when replay is on and the breadcrumbs when breadcrumbs are on.

* **Renderer, GPU and utility process crashes** are sent as soon as the minidump is written, with the screenshots taken and the breadcrumbs recorded up to then. If you turned on process-gone reports for `crashed` or `oom` exits, the report for that crash carries no screenshots or breadcrumbs, so they aren't sent twice.
* **Main-process crashes** are sent at the next launch, a few seconds after the app is ready, with the crashed run's screenshots when replay is on and its breadcrumbs when breadcrumbs are on.
* **Runs:** each minidump names the run that wrote it in the `bugsplat.run` crash key, and is sent with that run's screenshots and breadcrumbs. A minidump that names no run, such as one written by an earlier version of `@bugsplat/electron`, is sent without them. Minidumps that name their run also carry the id of that run's main process in the `bugsplat.main` crash key, which `@bugsplat/electron` uses to recognize a main-process crash when Electron doesn't name the process type.
* **Held back until its files are saved:** a minidump is sent only after its run's screenshots and breadcrumbs have been saved for it. If they can't be read or saved yet, the minidump is held back and tried again later, at a later launch if needed, and its run's directory is kept until then. Files saved for a minidump at an earlier launch are sent only for the features that are still on.
* **Left for a later launch:** a renderer, GPU or utility process minidump whose files weren't saved before the app closed is sent at a later launch with its run's breadcrumbs up to the crash. It carries the run's screenshots unless the app went on taking them for more than a few seconds after the crash. By then they no longer show the crash, so the minidump is sent without them.
* **Several instances:** an instance never sends another instance's screenshots or breadcrumbs with its minidumps, and it leaves the minidumps of an instance that is still running to that instance. Instances that share a `userData` folder keep one record of which minidumps were sent, how many runs tried each and when the last upload was attempted. Each instance reads the record again before it sends a minidump and before it saves the record. Nothing locks the record, so two instances that send the same minidump from an earlier run at the same time, such as two copies started together, can both send it, and BugSplat then receives that crash twice.
* **Retries and limits:** each minidump is sent once, unless two instances send the same one at the same time (see **Several instances** above). A minidump is tried in at most 5 runs of the app: each run makes one attempt and, if that fails, two more after 2 and 10 seconds. The run in which a renderer, GPU or utility process crashed counts as the first of the 5. At most 5 minidumps from earlier runs are sent per launch, newest first, and minidumps older than 7 days are not sent.
* **`native.rateLimit: true`** keeps its meaning: at most one upload is attempted an hour, as with Crashpad. Instances that share a `userData` folder share that hour, unless two of them attempt an upload at the same moment: then each can make one. That attempt isn't retried in the same run, though a failed one can be tried again at a later launch. A minidump that comes up within the hour is not sent.
* **`beforePost`** doesn't see native crashes, as with Crashpad's own upload.

### Several instances <a href="#several-instances" id="several-instances"></a>

Copies of the app that run at the same time with the same `userData` folder are supported, so you don't need `app.requestSingleInstanceLock()` for replay or breadcrumbs. Nothing locks the record of uploads that instances share, so two instances that act at the same time can both send the same minidump from an earlier run, or both attempt an upload within one hour of `native.rateLimit`. [Native crashes with replay or breadcrumbs](#native-crash-uploads) describes both.

* Each run writes to its own directory, `<userData>/bugsplat/runs/<run id>`, and holds a lock on a file in it while it runs: an exclusively opened file on Windows and macOS, and the process id and start time on Linux.
* A run that quits removes its directory, unless a minidump from one of its processes is still waiting for its files. Then the directory stays for a later launch.
* A run that crashed or was killed keeps its directory for the reports it left. At each launch, `@bugsplat/electron` removes the directories of runs that are over, beyond the newest 5, and any that were last written more than 7 days ago.
* The directory of a run that is still going is never touched.

## Symbols and source maps 🗺️

BugSplat automatically resolves Electron and Electron Framework symbol files. Upload symbols for the parts of your application that you build yourself with [@bugsplat/symbol-upload](../../introduction/development/working-with-symbol-files/upload-symbols-with-symbol-upload.md), for every released version.

Source maps let BugSplat map minified JavaScript function names, file names and line numbers back to their original values:

```json
{
    "scripts": {
        "upload-source-maps": "npx @bugsplat/symbol-upload -i $SYMBOL_UPLOAD_CLIENT_ID -s $SYMBOL_UPLOAD_CLIENT_SECRET -d ./dist -f \"**/*.js.map\""
    }
}
```

If your application uses a [node native addon](https://nodejs.org/api/addons.html), generate and upload Breakpad symbols from each binary with the `-m` argument:

```bash
npx @bugsplat/symbol-upload -i $SYMBOL_UPLOAD_CLIENT_ID -s $SYMBOL_UPLOAD_CLIENT_SECRET -d ./dist -f "**/*.node" -m
```

Verify that your symbols show up on the [Versions](https://app.bugsplat.com/v2/versions) page. Create client credentials on the [Integrations](https://app.bugsplat.com/v2/database/integrations) page.

## Upgrading from crashReporter and BugSplatNode 📢 <a href="#upgrading" id="upgrading"></a>

If your app calls `crashReporter.start` and creates `BugSplatNode` clients itself, from `bugsplat/node` or the deprecated `bugsplat-node` package, replace both with `init`:

* Remove your `crashReporter.start({ submitURL: 'https://<database>.bugsplat.com/post/electron/v2/crash.php', globalExtra: { product, version, key, email, comments } })` call: `init` starts the crash reporter with the same endpoint and sends `product`/`version` for you. Move `key`, `email` and `comments` to the `appKey`, `email` and `description` options so they can change at runtime.
* Remove your `BugSplatNode` client and your `uncaughtException`/`unhandledRejection` handlers in main; `init` installs them. Set `main: { exitOnUncaughtException: true }` if you quit after an error today. If you depend on `bugsplat-node`, remove it from `package.json`; `@bugsplat/electron` uses `bugsplat` for you.
* Remove the `bugsplat` client and `window.onerror` handler from each renderer and call `init()` from `@bugsplat/electron/renderer` instead; you can also drop the `connect-src https://<database>.bugsplat.com` CSP entry.

## Contributing 🤝

BugSplat loves open-source software! If you have suggestions on how we can improve this integration, please reach out to support@bugsplat.com, create an [issue](https://github.com/BugSplat-Git/bugsplat-electron/issues) in our [GitHub repo](https://github.com/BugSplat-Git/bugsplat-electron) or send us a [pull request](https://github.com/BugSplat-Git/bugsplat-electron/pulls).
