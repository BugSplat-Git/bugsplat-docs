---
description: >-
  Upload symbol files to BugSplat with the BugSplat CLI: install it, authenticate
  a build machine, upload Windows, macOS, and Linux symbols, and run it in
  GitHub Actions.
---

# Upload Symbols with the BugSplat CLI

`bugsplat symbols upload` sends a build's [symbol files](./) to BugSplat so its crash reports show function names and line numbers. One command covers Windows `.pdb`, `.exe`, and `.dll` files, macOS `.dSYM` bundles, and Breakpad `.sym` files, and it can generate `.sym` files from your binaries as it uploads. Run it for every build that sends crash reports: each build needs its own matching symbol files.

This page covers symbol uploads. The [BugSplat CLI](../web-services/bugsplat-cli.md) page describes every command and option.

{% hint style="info" %}
Uploaded symbols but still seeing missing function names or line numbers? See [Why are crashes missing symbols?](../../../education/faq/why-are-crashes-missing-symbols-function-names-and-or-line-numbers.md) to diagnose.
{% endhint %}

## Install

With Node.js 14.18 or later, install the CLI from npm:

```bash
npm install -g @bugsplat/cli
```

The package installs the `bugsplat` command. To run it without a global install, use `npx @bugsplat/cli`, for example `npx @bugsplat/cli symbols upload --help`.

On a machine without Node.js, install the binary with the installer script for your platform:

```bash
# macOS and Linux
curl --proto '=https' --tlsv1.2 -LsSf https://github.com/BugSplat-Git/bugsplat-cli/releases/latest/download/bugsplat-cli-installer.sh | sh
```

```powershell
# Windows
powershell -ExecutionPolicy Bypass -c "irm https://github.com/BugSplat-Git/bugsplat-cli/releases/latest/download/bugsplat-cli-installer.ps1 | iex"
```

You can also download the binary from the [releases page](https://github.com/BugSplat-Git/bugsplat-cli/releases). The downloads cover Windows x64, macOS on Apple silicon and Intel, and Linux x64 and arm64. The Linux builds are statically linked, so they run without the distribution's C library.

If macOS blocks `bugsplat` after you download it in a web browser, remove the quarantine attribute:

```bash
xattr -d com.apple.quarantine ./bugsplat
```

The [BugSplat for Windows](../../../sdks/desktop/windows/) SDK download includes the CLI as `Tools\bugsplat.exe`, and its samples' `SymbolUpload.ps1` scripts call it after each build.

Run `bugsplat --version` to check which version you have.

## Authenticate

On your own computer, sign in once with your browser:

```bash
bugsplat login
```

A build machine has no browser, so it uses an OAuth Client ID and Client Secret. Create them on the [Integrations](https://app.bugsplat.com/v2/database/integrations#oauth) page under the OAuth tab, with the **symbols** scope. See [OAuth2](../web-services/oauth2.md#client-credentials) for details. Set the credentials and your database as environment variables so they stay out of your build scripts and off the command line:

| Environment variable | Value |
| --- | --- |
| `BUGSPLAT_DATABASE` | Your database |
| `BUGSPLAT_CLIENT_ID` | The Client ID |
| `BUGSPLAT_CLIENT_SECRET` | The Client Secret |

If your build already sets `SYMBOL_UPLOAD_CLIENT_ID` and `SYMBOL_UPLOAD_CLIENT_SECRET` for the `symbol-upload` tool, the CLI reads those too. You can also pass `-b`, `--client-id`, and `--client-secret` on the command line.

## Upload

Pass the application name and version your app reports in its crashes, the folder to search with `-d`, and a glob that selects the files with `-f`:

```bash
bugsplat symbols upload -a MyApp -v 1.0.0 -d build/Release -f "**/*.{pdb,exe,dll}"
```

`-f` defaults to `*.js.map`, so pass your own pattern for a native build. `**` searches every folder below `-d`, and `{a,b}` matches either name.

Add `--dry-run` to list the files a glob selects, with each file's debug id, without uploading anything:

```bash
bugsplat symbols upload -a MyApp -v 1.0.0 -d build/Release -f "**/*.{pdb,exe,dll}" --dry-run
```

### Windows

Upload the `.pdb`, `.exe`, and `.dll` files of every build you distribute. BugSplat needs all three to show complete call stacks:

```bash
bugsplat symbols upload -a MyApp -v 1.0.0 -d build/Release -f "**/*.{pdb,exe,dll}"
```

In a Visual Studio post-build event, point `-d` at the output folder:

```batch
bugsplat symbols upload -a MyApp -v 1.0.0 -d "$(OutDir)\" -f "*.{pdb,exe,dll}"
```

`$(OutDir)` ends with a backslash. The second backslash before the closing quote keeps Windows from reading `\"` as an escaped quote, so leave it in.

### macOS and iOS

Point `-d` at the build folder, `.app`, or `.xcarchive`, and search for `.dSYM` bundles. Each bundle uploads as one unit:

```bash
bugsplat symbols upload -a MyApp -v 1.0.0 -d build/MyApp.xcarchive -f "**/*.dSYM"
```

### Linux and Breakpad .sym files <a href="#dump-syms" id="dump-syms"></a>

Upload Breakpad `.sym` files you have already generated:

```bash
bugsplat symbols upload -a MyApp -v 1.0.0 -d build/symbols -f "**/*.sym"
```

To generate `.sym` files from your binaries as you upload, add `-m` (`--dump-syms`). The CLI runs [dump\_syms](https://github.com/mozilla/dump_syms) on each selected ELF, Mach-O, PE, or PDB file or `.dSYM` bundle, and uploads the `.sym` file in place of the binary. dump\_syms is built into the CLI, so there is nothing else to install:

```bash
bugsplat symbols upload -a MyApp -v 1.0.0 -d build -f "**/*.so" -m
```

### Remove an upload

To remove the symbol files of one application version, for example to upload a rebuilt version under the same number:

```bash
bugsplat symbols delete -a MyApp -v 1.0.0
```

The command asks you to confirm at a terminal. In a script, add `--yes`.

### Self-hosted symbol servers

`-l` (`--local-path`) copies the selected files into a symbol server folder layout and uploads nothing. Sync that folder to your own storage and connect it as described in [Symbol Servers](symbol-servers.md):

```bash
bugsplat symbols upload -f "**/*.{pdb,exe,dll}" -l ./symbol-server
```

## GitHub Actions

Install the CLI from npm in one step and upload in the next. Store the database, Client ID, and Client Secret as repository secrets. These steps work on the Windows, macOS, and Linux runners:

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

To keep builds repeatable, install a specific version, for example `npm install -g @bugsplat/cli@0.5.0`. Other CI systems use the same two commands with their own way of setting secrets as environment variables.

{% hint style="info" %}
On Linux, `bugsplat` verifies HTTPS connections with the CA certificates installed on the system. A minimal container image, such as `node:22-slim`, has none, so install the image's `ca-certificates` package first.
{% endhint %}

## Coming from symbol-upload

The [`symbol-upload` tool](upload-symbols-with-symbol-upload.md) remains fully supported. `bugsplat symbols upload` keeps its short options, so most commands move over by changing the first words and moving the Client ID and Client Secret into environment variables:

```bash
# symbol-upload
symbol-upload -b fred -a MyApp -v 1.0.0 -i your-client-id -s your-client-secret -d build/Release -f "**/*.{pdb,exe,dll}"

# BugSplat CLI, with BUGSPLAT_CLIENT_ID and BUGSPLAT_CLIENT_SECRET set
bugsplat symbols upload -b fred -a MyApp -v 1.0.0 -d build/Release -f "**/*.{pdb,exe,dll}"
```

A pattern written with `+(...)`, such as `**/*.+(exe|dll|pdb)`, is written with braces: `**/*.{exe,dll,pdb}`. [Coming from symbol-upload](../web-services/bugsplat-cli.md#coming-from-symbol-upload) on the BugSplat CLI page maps every option.
