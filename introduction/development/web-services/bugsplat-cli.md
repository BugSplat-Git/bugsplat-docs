---
description: >-
  Install the BugSplat CLI, sign in, read crash reports and crash groups, post
  User Feedback, crash, and error reports, and inspect, find, upload, and
  delete symbol files from a terminal, a build script, or a coding agent.
---

# BugSplat CLI

List this week's crash groups, read a crash report's call stack, and upload a build's symbol files from one command: `bugsplat`. The BugSplat CLI is for people at a terminal, for build scripts, and for coding agents:

* At a terminal, you sign in once in your browser and work in every database your BugSplat login can open.
* A build script or CI job uploads symbol files with a Client ID and Client Secret it reads from environment variables.
* A coding agent that can run shell commands gets the same crash data the [MCP server](mcp-server/)'s tools return. An agent that runs where no browser can open, such as a container, signs in the way a CI job does.
* A script or an agent [posts a report](#post-reports) to a database: a User Feedback report, a crash file, or a JavaScript error.

## Install

```bash
npm install -g @bugsplat/cli
```

The package installs the `bugsplat` command on macOS, Linux, and Windows, on x64 and arm64. You need Node.js 14.18 or later to install the package and to run `bugsplat`, because the command starts the binary for your platform through Node.js. On a machine without Node.js, download the binary for your platform from the [releases page](https://github.com/BugSplat-Git/bugsplat-cli/releases). The binary runs without Node.js.

`bugsplat --version` prints the version, and `bugsplat --help` lists the commands. Every command has its own `--help`, for example `bugsplat reports list --help`.

## Sign in

```bash
bugsplat login
```

`bugsplat login` opens your browser so you can sign in to BugSplat. With `--no-browser`, it prints the sign-in URL and leaves opening it to you. `bugsplat whoami` shows who is signed in, and `bugsplat logout` deletes the stored session.

The CLI stores your session in your operating system's keychain. On a machine without a keychain, such as a container, it stores the session in a file. On macOS and Linux, only your user can read that file. On Windows, the file has its folder's permissions, and the default folder is inside your user profile. The file is in the `bugsplat` folder of your user configuration directory: `~/.config/bugsplat` on Linux, `~/Library/Application Support/bugsplat` on macOS, and `%APPDATA%\bugsplat` on Windows. Two environment variables change where the session goes:

| Environment variable | Value |
| --- | --- |
| `BUGSPLAT_TOKEN_STORE` | `file` stores the session in the file. `keychain` stores it in the keychain. `auto`, the default, uses the keychain when the machine has one and the file when it doesn't. |
| `BUGSPLAT_CONFIG_DIR` | A folder to use in place of the `bugsplat` folder above. On Windows, choose a folder that only your user can read. |

## Sign in from CI

A build machine has no browser, so it authenticates with an OAuth Client ID and Client Secret. Create the pair as described in [OAuth2](oauth2.md#client-credentials). Each pair belongs to one database. A client with the **symbols** scope can upload symbols. To read crash data as well, create the client with the **restricted** scope.

Set the credentials as environment variables, or pass `--client-id` and `--client-secret`:

| Environment variable | Value |
| --- | --- |
| `BUGSPLAT_DATABASE` | Your database |
| `BUGSPLAT_CLIENT_ID` | The Client ID |
| `BUGSPLAT_CLIENT_SECRET` | The Client Secret |

The CLI also reads `SYMBOL_UPLOAD_CLIENT_ID` and `SYMBOL_UPLOAD_CLIENT_SECRET`, the variables the `symbol-upload` tool uses. When a Client ID and Client Secret are set, the CLI uses them and ignores any stored session.

These GitHub Actions steps install the CLI and upload the Windows symbols of a build:

```yaml
- name: Install the BugSplat CLI
  run: npm install -g @bugsplat/cli

- name: Upload symbols to BugSplat
  env:
    BUGSPLAT_DATABASE: ${{ secrets.BUGSPLAT_DATABASE }}
    BUGSPLAT_CLIENT_ID: ${{ secrets.BUGSPLAT_CLIENT_ID }}
    BUGSPLAT_CLIENT_SECRET: ${{ secrets.BUGSPLAT_CLIENT_SECRET }}
  run: bugsplat symbols upload -a MyApp -v 1.0.0 -d build/Release -f "**/*.{pdb,exe,dll}"
```

{% hint style="info" %}
On Linux, `bugsplat` verifies HTTPS connections with the CA certificates installed on the system. A minimal container image, such as `node:22-slim`, has none, and commands fail with `No CA certificates were loaded from the system`. Install the image's `ca-certificates` package first.
{% endhint %}

## Choose a database

Name the database with `--database` (`-b`) on any command, or set `BUGSPLAT_DATABASE`:

```bash
bugsplat groups list -b fred
```

`bugsplat databases list` lists the databases you can open and marks your default database. The commands that work with crash data (`reports`, `groups`, `versions`, `defects`, `symbols list`, and `tool call`) use your default database when you don't name one. `bugsplat symbols upload` and `bugsplat symbols delete` change one database's symbol files, so name the database for them. `bugsplat feedback create` and `bugsplat reports upload` don't use your default database, so name the database for them as well.

## Commands

| Command | What it does |
| --- | --- |
| `bugsplat login`, `logout`, `whoami` | Sign in through your browser, sign out, and show who is signed in |
| `bugsplat databases list` | List the databases you can open |
| `bugsplat reports list`, `reports get <id>`, `reports reprocess <id>` | List crash reports, show one, or ask BugSplat to process one again |
| `bugsplat groups list`, `groups get <id>`, `groups set-status <id> <status>` | List crash groups, show one, or change its status |
| `bugsplat versions list` | List application versions |
| `bugsplat defects create`, `link`, `unlink` | File a crash group as a defect in your issue tracker, link it to a defect that already exists, or remove the link |
| `bugsplat reports upload <file>` | Post a crash file to a database, or with `--stack-trace` an error from a stack trace in text |
| `bugsplat feedback create` | Post a User Feedback report to a database |
| `bugsplat tool list`, `tool call <name>` | List the tools of BugSplat's MCP server, or call one by name |
| `bugsplat symbols list` | List the symbol files uploaded to a database |
| `bugsplat symbols info <file>...` | Print each file's debug id, module name, and type |
| `bugsplat symbols find` | Search folders for symbol files that match debug ids or names |
| `bugsplat symbols upload`, `symbols delete` | Upload an application version's symbol files, or delete them |
| `bugsplat symbols dump <file>...` | Generate Breakpad `.sym` files from binaries, without uploading them |
| `bugsplat completions <shell>` | Print a completion script for bash, zsh, fish, PowerShell, or elvish |

## Crash data

The `databases`, `reports`, `groups`, `versions`, `defects`, and `symbols list` commands call the tools of BugSplat's hosted [MCP server](mcp-server/), so `bugsplat groups list` returns what a coding agent gets from the `list-groups` tool. The options are the tool's arguments, written with hyphens: the `stackKeyId` argument is `--stack-key-id`. `bugsplat reports upload` is the exception: it [posts a report](#post-reports) and calls no tool.

This command lists the crash groups in MyGame 2.1 that affected five or more users since November 1, with the most affected users first:

```bash
bugsplat groups list --application MyGame --version '2.1.*' --users '{"gte":5}' --start-date 2026-11-01 --sort-by users
```

This command lists the crash reports since November 16 from players with GeForce cards, except on version 1.0. `--attribute` matches a custom attribute, here `GPU`, and you can repeat it:

```bash
bugsplat reports list --attribute GPU='GeForce*' --version '{"ne":"1.0"}' --start-date 2026-11-16
```

A filter takes plain text, a JSON array of values, or a JSON object of operators such as `{"gte":5}`. Put a JSON filter in single quotes so your shell passes it through unchanged. [Filters](mcp-server/tools.md#filters) on the MCP Tools page lists the operators, and each command's `--help` lists its filters.

The list commands print one page at a time. `--page-size` sets the page length and `--page` picks the page.

`bugsplat reports get <id>` and `bugsplat groups get <id>` show one crash report or one crash group in full. The ids come from the list commands.

Some commands change data:

* `bugsplat groups set-status <id> <status>` marks a crash group `open`, `fixed`, `regression`, or `ignored`. The web app shows a fixed crash group as Closed.
* `bugsplat defects create <group-id>` files a crash group as a new defect in the issue tracker connected to the database. `defects link <group-id> <defect-id>` links the crash group to a defect that already exists, and `defects unlink <group-id>` removes the link.
* `bugsplat reports reprocess <id>` asks BugSplat to process a crash report again, for example after you upload its symbols.

`defects create`, `defects link`, and `reports reprocess --force` ask you to confirm at a terminal. In a script, add `--yes`.

## Text and JSON output

Commands print plain text by default. Add `--json` to any command to print JSON for a script:

```bash
bugsplat groups list --status open --json
```

For the commands that call an MCP tool, `--json` prints the JSON document the tool returns. Its field names follow the tool's argument names, such as `stackKeyId`, `application`, and `version`. A list command's document has the `database`, an array named for what the command lists (`reports`, `groups`, `versions`, or `symbols`), `page`, `pageSize`, and `hasMore`, which is `true` when there may be another page. [Output format](mcp-server/tools.md#output-format) on the MCP Tools page describes the documents.

Results go to stdout, and errors go to stderr. `--quiet` prints only results and errors, and `--verbose` prints more detail about what the command is doing.

## Call an MCP tool by name

`bugsplat tool list` lists the MCP server's tools and their arguments. `bugsplat tool call` calls one by name, which reaches every tool the server has, including a tool that has no command of its own:

```bash
bugsplat tool call list-groups application=MyGame pageSize=5
```

Arguments are `key=value` pairs. The CLI sends each value as the JSON type the tool accepts for that argument: `version=1.0` stays text, `pageSize=5` is a number, and `status='["open","fixed"]'` is an array. To pass the arguments as one JSON object, use `--args`:

```bash
bugsplat tool call list-groups --args '{"status":["open","regression"],"linkedDefect":false}'
```

[MCP Tools](mcp-server/tools.md) lists every tool and its arguments.

## Post reports

`bugsplat feedback create` and `bugsplat reports upload` add a report to a database from a shell, without an SDK. Each sends the report to the database you name with `--database` (`-b`) or `BUGSPLAT_DATABASE`. A report holds only what the options pass: the CLI adds no user, email, or host name, and nothing it reads from the environment. As with every report, BugSplat records the IP address the report arrives from.

### Scenarios

**Migrate crashes from another crash reporting service.** Export the minidumps and other crash files from the old service, upload the symbol files for each version with `bugsplat symbols upload`, then post each crash with `bugsplat reports upload` under the application name and version it came from. Pass the old service's id with `--attribute` so you can find the crash again, and space the uploads out to stay under the [rate limits](#rate-limits). Run the first few with `--dry-run` to check the type and files the CLI picks.

```bash
for dump in export/MyGame-2.1.0/*.dmp; do
    bugsplat reports upload "$dump" -b fred -a MyGame -v 2.1.0 \
        --attribute migrated-from="$(basename "$dump" .dmp)"
    sleep 2
done
```

**Report a crash in a third-party tool an agent runs.** When a compiler, game engine, or other tool crashes in an agent's runtime environment and leaves a crash file, the agent can post it to your database under the tool's name and version, with the tool's log attached. The crash then shows up on the Crashes page beside your own, and its crash group collects every later run that hits the same crash:

```bash
bugsplat reports upload ~/.cache/tool/crash.dmp -a third-party-tool -v 4.2.1 \
    --description "Crashed while building the release target" --attach tool.log
```

**Let your agents report bugs and friction to your team.** An agent that runs in its own execution environment can file what it runs into with `bugsplat feedback create`: `Bug` for a bug in the code, and `Friction`, `Configuration`, or `Idea` for the other things it wants to record, such as a slow step, a missing permission, or a confusing error. A group can also be narrower, such as `UX (Menus)` or `UX (Gameplay)` for feedback an autonomous QA agent leaves while it plays through a game. Feedback in the same group goes into one crash group and the description holds the specifics of each report, so the database becomes a running list of the errors your agents hit and how often they hit them:

```bash
bugsplat feedback create -a my-agent -v 1.4.0 --group Bug \
    --description "Checkout times out when the cart holds more than 99 items."
```

The database's integrations apply to these reports as to any other. The [alerts](../../../integrations/messanger-apps/) you set up for new reports and new groups tell your team in Slack, Microsoft Teams, Discord, or a webhook when an agent reports something, and the Create Defect button or [automatic issue creation](../../../integrations/issue-trackers/automatic-issue-creation.md) files it in your issue tracker. See [User Feedback](#user-feedback).

**Report errors from scripts and CI jobs.** A build script or a CI job that fails can post the failure with `bugsplat feedback create`, attaching its log with `--attach`, or post a Node.js error's stack trace with `bugsplat reports upload --stack-trace`. See [Errors from a stack trace](#errors-from-a-stack-trace).

**Test a BugSplat setup.** Post a known crash file to a new database to check that symbols match and that alerts and issue tracker integrations fire, without building and crashing the app.

### User Feedback

`bugsplat feedback create` posts a [User Feedback](user-feedback.md) report. `--group` is required. It names the category the feedback is filed under, such as `Bug`, `Friction`, `Configuration`, or `Idea`, or a narrower one such as `UX (Menus)`, `UX (Gameplay)`, or `UX (Characters)`. Feedback in the same group goes into one crash group, and the specifics of a report go in `--description`:

```bash
bugsplat feedback create -b fred -a my-agent -v 1.4.0 \
    --group Bug \
    --description "Checkout times out when the cart holds more than 99 items." \
    --user build-bot --attribute runner=linux-arm64 --attach build.log
```

The command prints the new report's id and the address of the report in the web app:

```
Created user feedback 4821 in fred
https://app.bugsplat.com/v2/crash?database=fred&id=4821
```

A User Feedback report works with the integrations a database already has. The **Create Defect** button on the report's Crash page or on its Crash Group page files the crash group as a defect in your [issue tracker](../../../integrations/issue-trackers/), and [automatic issue creation](../../../integrations/issue-trackers/automatic-issue-creation.md) applies to User Feedback reports and their crash groups. The [alerts](../../../integrations/messanger-apps/) set up for new reports and new groups in Slack, Microsoft Teams, Discord, or a webhook include User Feedback reports.

### Crash files

`bugsplat reports upload` posts a crash file together with the other files of the same crash. Use the application name and version you uploaded the symbol files with:

```bash
bugsplat reports upload crash.dmp -b fred -a MyApp -v 2.1.0 --attach app.log
```

```
Type: crashpad, from the operating system recorded in the minidump.
Uploaded crash report 4822 to fred
https://app.bugsplat.com/v2/crash?database=fred&id=4822
```

`--type` says what the crash file is:

| `--type` | The crash file | Stored as | Worth attaching |
| --- | --- | --- | --- |
| `windows` | A minidump from a Windows application | Its own name, with `.dmp` added if it has another extension | |
| `crashpad` | A minidump from Crashpad or Breakpad, on any operating system | The same | |
| `dotnet` | A minidump from a .NET Framework application | Its own name if it ends in `.dmp`, `.netdmp`, or `.net64dmp`, otherwise with `.dmp` added | |
| `electron` | A minidump from an Electron application | As for `windows` | |
| `unity` | A minidump from a Unity player on Windows | As for `windows` | `Player.log` |
| `unreal` | The minidump from the crash folder of an Unreal Engine game on Windows: `UEMinidump.dmp`, or `UE4Minidump.dmp` from Unreal Engine 4 | As for `windows` | The folder's `CrashContext.runtime-xml`, its log, and its other files |
| `unreal-linux` | `CrashContext.runtime-xml` from an Unreal Engine crash folder that has no minidump, as on a Linux server | `CrashContext.runtime-xml` | The folder's log and its other files |
| `macos` | A crash report in Apple's text format from a macOS application, as PLCrashReporter writes it | Its own name, with `.crashlog` added if it has another extension | |
| `ios` | The same, from an iOS application | The same | |
| `java` | The `.jdmp` file that the BugSplat [Java SDK](../../../sdks/desktop/java.md) writes for an exception | Its own name, with `.jdmp` added if it has another extension | |
| `xml` | A report in BugSplat's XML format | `bsCrashReport.xml` | |

`--type` is optional for a minidump. When you leave it out, the CLI reads the operating system recorded in the minidump and uses `windows` for a minidump made on Windows and `crashpad` for one made anywhere else. The CLI prints its choice to standard error, as in the first line of the output above, and `--quiet` hides that line. The CLI never picks `dotnet`, `electron`, `unity`, or `unreal`, so pass those yourself. Pass `--type crashpad` for a Windows minidump whose symbols were uploaded as Breakpad `.sym` files.

Every other crash file needs `--type`.

The CLI checks the crash file against its type before it sends anything, and refuses a file that does not match:

* A minidump is recognized by its header.
* An Apple crash report is UTF-8 text with at least one thread header line, such as `Thread 0 Crashed:`, and a `Binary Images:` section. The CLI refuses a crash report in Apple's JSON format (`.ips`) and a PLCrashReporter report that was not converted to text.
* `unreal-linux` takes an XML file whose root element is `FGenericCrashContext`.
* `java` and `xml` take an XML file whose root element is `report`.

The CLI stores the crash file under the name in the table: `app.mdmp` is stored as `app.mdmp.dmp`, `MyApp.crash` as `MyApp.crash.crashlog`, and an XML report under any name as `bsCrashReport.xml`.

#### Unreal Engine crashes

An Unreal Engine crash is a folder of files. Pass the folder's minidump as the crash file and each other file of the folder with `--attach`:

```bash
bugsplat reports upload UEMinidump.dmp --type unreal -b fred -a MyGame -v 1.0 \
    --attach CrashContext.runtime-xml --attach MyGame.log
```

When the folder has no minidump, as on a Linux server, pass `CrashContext.runtime-xml` as the crash file:

```bash
bugsplat reports upload CrashContext.runtime-xml --type unreal-linux \
    -b fred -a MyGameServer -v 1.0 --attach MyGame.log
```

The command takes files and no folders, so a report holds exactly the files you name. When a report includes `CrashContext.runtime-xml`, BugSplat takes the report's attributes from that file, and the values passed with `--attribute` are not kept.

### Errors from a stack trace

With `--stack-trace`, `bugsplat reports upload` posts an error from a stack trace in text, with no crash file. `--stack-trace` takes a file, or `-` to read the stack trace from standard input, and requires `--type`. The only stack trace type is `javascript`: the text of an `Error`'s `stack`, from a browser or Node.js.

The stack trace is UTF-8 text with the error's name and message on the first line, then one `at ...` line for each frame:

```bash
bugsplat reports upload --stack-trace error.txt --type javascript \
    -b fred -a build-script -v 3.0.2 --description "Nightly build failed"
```

```
Uploaded error report 4823 to fred
https://app.bugsplat.com/v2/crash?database=fred&id=4823
```

`--stack-trace -` reads the stack trace from standard input:

```bash
node -p "new Error('Config has no user').stack" | bugsplat reports upload \
    --stack-trace - --type javascript -b fred -a build-script -v 3.0.2
```

### Options

| Option | Commands | What it does |
| --- | --- | --- |
| `-a`, `--application` | Both, required | Application name the report is filed under |
| `-v`, `--version` | Both, required | Application version the report is filed under |
| `--group <TEXT>` | `feedback create`, required | Category the feedback is filed under, such as `Bug` or `Friction`. Feedback in the same group goes into one crash group. |
| `<FILE>` | `reports upload` | The crash file: a minidump, or the file that `--type` names. Leave it out when you pass `--stack-trace`. |
| `--stack-trace <FILE>` | `reports upload` | A file that holds a stack trace in text, or `-` to read it from standard input. Requires `--type`. |
| `--type <TYPE>` | `reports upload` | What the report holds: one of the [crash file types](#crash-files), or `javascript` for a stack trace. Optional for a minidump, required for any other crash file and with `--stack-trace`. |
| `--description <TEXT>` | Both | Description of the problem, shown on the report |
| `--user <TEXT>` | Both | User to record on the report |
| `--email <TEXT>` | Both | Email address to record on the report |
| `--key <TEXT>` | Both | Application key to record on the report |
| `--attribute <NAME=VALUE>` | Both | Custom attribute to record on the report. Repeat it for several attributes. |
| `--attach <FILE>` | Both | File to store with the report, under its file name. Repeat it for several files. For a crash file, this is how the other files of the same crash are sent. |
| `--dry-run` | Both | Print what would be sent, including each file and its size, and send nothing |

Each `--attach` file is stored under its file name, so two files of one report can't share a name. The CLI refuses an empty file, and a file whose name BugSplat reserves for the report itself:

* another `.dmp`, `.netdmp`, or `.net64dmp` file beside a minidump
* another `.crashlog` file with `macos` or `ios`, another `.jdmp` file with `java`, and `bsCrashReport*.xml` with `xml`
* `CrashContext.runtime-xml` with `unreal-linux`
* `javascriptCallStack.txt` or `exceptions.json` beside a stack trace
* `feedback*.json` or `feedback*.xml` beside feedback

### Dry run and JSON output

Run either command with `--dry-run` first to check what it would send:

```bash
bugsplat reports upload crash.dmp -b fred -a MyApp -v 2.1.0 --attach app.log --dry-run
```

```
Type: crashpad, from the operating system recorded in the minidump.
Dry run: nothing was sent.
POST https://fred.bugsplat.com/api/commitS3CrashUpload
  database: fred
  appName: MyApp
  appVersion: 2.1.0
  crashType: Crashpad
  crashTypeId: 5
Files (sent first, as one zip archive, to a storage URL BugSplat provides):
  crash.dmp (482133 bytes)
  app.log (20480 bytes)
```

A file stored under another name is listed with both names, for example `app.mdmp.dmp (482133 bytes, from app.mdmp)`.

With `--json`, both commands print one object. The `bugsplat feedback create` command above prints:

```json
{
  "dryRun": false,
  "id": 4821,
  "url": "https://app.bugsplat.com/v2/crash?database=fred&id=4821",
  "database": "fred",
  "application": "my-agent",
  "version": "1.4.0",
  "type": "feedback",
  "request": {
    "url": "https://fred.bugsplat.com/post/feedback/",
    "fields": {
      "database": "fred",
      "appName": "my-agent",
      "appVersion": "1.4.0",
      "title": "Bug",
      "description": "Checkout times out when the cart holds more than 99 items.",
      "user": "build-bot",
      "attributes": "{\"runner\":\"linux-arm64\"}"
    },
    "files": [
      { "name": "build.log", "path": "build.log", "size": 18412 }
    ],
    "zipped": false
  }
}
```

* `id` is the new report's id, which `bugsplat reports get <id>` takes, and `url` is the address of the report in the web app. In a dry run, `dryRun` is `true` and `id` and `url` are `null`.
* `type` is `feedback`, `javascript`, or the crash file type.
* `request.fields` holds the form fields as sent. The group is sent in the field named `title`. `attributes` is the JSON object of the `--attribute` values, as a string.
* `request.files` lists each file sent, with its size in bytes. The CLI sends each file's name and never its path. `request.zipped` is `true` for a crash file, whose files are sent as one zip archive.

### Rate limits

BugSplat limits how fast a database takes reports for one application version, and how fast it takes them from one IP address. A report posted with the CLI counts toward those limits like a report from an SDK. See [How Does Crash Rate Limiting Work?](../../../education/faq/how-does-crash-rate-limiting-work.md).

When BugSplat turns a report down, the command prints an error, exits with code 1, and does not send the report again. For a crash file, the error holds the reason BugSplat gave. For User Feedback and for a stack trace, BugSplat gives no reason, so the error lists the possible causes.

If a script or an agent posts many reports, space them out, and wait a minute before posting again after one is turned down.

## Symbol files

### Inspect local files

`bugsplat symbols info` prints the module name, debug id, and type of each file you name: PE, PDB, portable PDB, ELF, Mach-O, or Breakpad `.sym`. The command also reads `.dSYM`, `.app`, and `.xcarchive` bundles.

```bash
bugsplat symbols info build/Release/MyApp.pdb
```

### Find files by debug id or name

`bugsplat symbols find` searches folders for symbol files by debug id or by name:

```bash
bugsplat symbols find --debug-id E546B55B6D214E86871B40AC35CD0D461 --path ./build --path ~/symbols
bugsplat symbols find --name myapp.pdb --path .
bugsplat symbols find --path ./build
```

| Option | What it does |
| --- | --- |
| `--debug-id <ID>` | Debug id to look for, in any case, with or without dashes. Repeat it for several ids. |
| `--name <NAME>` | File or module name to look for, in any case, with globs. Repeat it for several names. |
| `--path <DIR>` | Folder to search. Repeat it for several folders. Defaults to the current folder. |
| `--max-depth <N>` | How many levels below each `--path` to search. `1` is only the files directly in it. |
| `--no-ignore` | Also search `.git`, `node_modules`, and the other folders skipped by default |
| `--follow` | Follow symbolic links |

With no `--debug-id` or `--name`, the command lists every symbol file it finds. With both, it reports a file that matches either. The command exits with 1 when a requested id or name was not found.

### Upload

`bugsplat symbols upload` uploads the symbol files of one application version. Use the application name and version the app reports in crashes:

```bash
bugsplat symbols upload -a MyApp -v 1.0.0 -d build/Release -f "**/*.{pdb,exe,dll}"
```

| Option | What it does |
| --- | --- |
| `-a`, `--application` | Application name. Defaults to the `name` in `./package.json`. |
| `-v`, `--version` | Application version. Defaults to the `version` in `./package.json`. |
| `-d`, `--directory` | Base directory to search for symbol files. Defaults to the current directory. |
| `-f`, `--files` | Glob, relative to the directory, that selects the files to upload. Defaults to `*.js.map`, so a native build passes its own pattern. |
| `-w`, `--workers` | Number of files to upload at once. Defaults to the number of CPU cores or 8, whichever is larger. |
| `-l`, `--local-path` | Copy the files into a symbol server folder layout in this folder and upload nothing. See [Symbol Servers](../working-with-symbol-files/symbol-servers.md). |
| `--dry-run` | List the files that would be uploaded, with each file's debug id, and upload nothing |
| `-m`, `--dump-syms` | Generate a Breakpad `.sym` file from each selected binary and upload that in place of the binary |

Run the command with `--dry-run` first to check what a glob selects.

### Delete

`bugsplat symbols delete` deletes every symbol file of one application version, and requires `-a` and `-v`:

```bash
bugsplat symbols delete -a MyApp -v 1.0.0
```

The command asks you to confirm at a terminal. In a script, add `--yes`.

### List uploaded files

`bugsplat symbols list` lists the symbol files uploaded to a database. Filter the list with `--application`, `--version`, `--name`, and `--debug-id`:

```bash
bugsplat symbols list --application MyApp --version 1.0.0
```

### Breakpad .sym files

`bugsplat symbols dump` generates Breakpad `.sym` files with [dump_syms](https://github.com/mozilla/dump_syms) from ELF, Mach-O, PE, or PDB files, or from `.dSYM` bundles, and uploads nothing. `-o` names the folder to write the files to, which defaults to the current folder:

```bash
bugsplat symbols dump build/libmyapp.so -o syms
```

To generate and upload in one step, add `-m` (`--dump-syms`) to `bugsplat symbols upload`.

## Coming from symbol-upload

`bugsplat symbols upload` does what the [`symbol-upload` tool](../working-with-symbol-files/upload-symbols-with-symbol-upload.md) does and keeps its short flags, so most commands translate by changing the first words:

```bash
# before
npx @bugsplat/symbol-upload -b fred -a MyApp -v 1.0.0 -d build/Release -f "**/*.{pdb,exe,dll}"

# after
bugsplat symbols upload -b fred -a MyApp -v 1.0.0 -d build/Release -f "**/*.{pdb,exe,dll}"
```

| `symbol-upload` | `bugsplat symbols upload` |
| --- | --- |
| `-b`, `--database` | `-b`, `--database`. `BUGSPLAT_DATABASE` still works. |
| `-a`, `--application` | `-a`, `--application` |
| `-v`, `--version` | `-v`, `--version` |
| `-f`, `--files` | `-f`, `--files`. The default is still `*.js.map`. |
| `-d`, `--directory` | `-d`, `--directory`. The default is still the current directory. |
| `-w`, `--workers` | `-w`, `--workers` |
| `-l`, `--localPath` | `-l`, `--local-path` |
| `-i`, `--clientId` | `--client-id`, or `BUGSPLAT_CLIENT_ID`. `SYMBOL_UPLOAD_CLIENT_ID` still works. |
| `-s`, `--clientSecret` | `--client-secret`, or `BUGSPLAT_CLIENT_SECRET`. `SYMBOL_UPLOAD_CLIENT_SECRET` still works. |
| `-r`, `--remove` | A separate command: `bugsplat symbols delete -b fred -a MyApp -v 1.0.0` |
| `-m`, `--dumpSyms` | `-m`, `--dump-syms` |
| `-h`, `--help` | `-h`, `--help` |

What changes:

* Long options with two words are written with a hyphen: `--local-path`, `--client-id`, `--client-secret`.
* The Client ID and Client Secret have no short flags. Use the long options or the environment variables.
* `bugsplat symbols upload` uploads every file that has a debug id, so `.so`, `.dylib`, and extensionless binaries matched by your `-f` pattern upload too. The `symbol-upload` tool skips them.
* `bugsplat symbols delete` requires `-a` and `-v`, and asks you to confirm at a terminal. In a script, add `--yes`.

## Global options

These options work with every command:

| Option | Environment variable | What it does |
| --- | --- | --- |
| `--database`, `-b` | `BUGSPLAT_DATABASE` | The BugSplat database to use |
| `--client-id` | `BUGSPLAT_CLIENT_ID`, `SYMBOL_UPLOAD_CLIENT_ID` | OAuth Client ID for the database, for CI |
| `--client-secret` | `BUGSPLAT_CLIENT_SECRET`, `SYMBOL_UPLOAD_CLIENT_SECRET` | OAuth Client Secret for the database, for CI |
| `--api-url` | `BUGSPLAT_API_URL`, `BUGSPLAT_HOST` | Base URL of the BugSplat API. Defaults to `https://api.bugsplat.com`. |
| `--json` | | Print JSON in place of text |
| `--quiet`, `-q` | | Print only results and errors |
| `--verbose` | | Print more detail about what the command is doing |

## Exit codes

| Exit code | Meaning |
| --- | --- |
| 0 | The command succeeded |
| 1 | The command failed |
| 2 | Usage error, such as a missing argument or a filter that is not valid JSON |
| 3 | Not signed in. Run `bugsplat login`, or set a Client ID and Client Secret. |
