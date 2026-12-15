# Symbol Files

Symbol files are critical to getting useful data from your crashes. [Windows](../../../sdks/desktop/windows/), [Breakpad](../../../sdks/desktop/breakpad.md), [Crashpad](../../../sdks/desktop/crashpad), [MacOS](../../../sdks/desktop/macos.md), [Xbox](../../../sdks/game-development/xbox.md), [PlayStation](../../../sdks/game-development/playstation.md), [Nintendo Switch 2](../../../sdks/game-development/nintendo.md), and some [JavaScript](../../../sdks/web/javascript.md) applications require uploading symbol files to generate call stacks that contain function names and line numbers. The symbol upload process can be automated as part of your build. Many of our SDKs require symbols, which can be uploaded and managed via the [Versions](https://app.bugsplat.com/v2/versions) page.

For additional information regarding Symbol files, please visit the [documentation](../../../sdks/) specific to your application's platform.

### What are Symbols?

Symbols are files containing information to map the crash report's call stack to file names and line numbers in source code.

### Using Symbols

[Windows C++](../../../sdks/desktop/windows/) and [.NET](../../../sdks/desktop/bugsplat-for-dot-net.md) symbol files have **.exe**, **.pdb**, and **.dll** extensions.

For [Crashpad](../../../sdks/desktop/crashpad) applications, symbols files contain **.sym** extensions.

For [macOS](../../../sdks/desktop/macos.md) applications, symbols files end with a **.dSYM** extension.

For TypeScript and [JavaScript](../../../sdks/web/javascript.md) applications, symbols are files with a **.js.map** extension.

Upload symbol files with the [BugSplat CLI](upload-symbols-with-the-bugsplat-cli.md)'s `bugsplat symbols upload` command. With the `-m` argument, the command [generates Crashpad **.sym** files](upload-symbols-with-the-bugsplat-cli.md#dump-syms) from your binaries as it uploads them. The [symbol-upload](upload-symbols-with-symbol-upload.md) tool remains fully supported. The CLI takes the same short options as `symbol-upload`, except for the Client ID and Client Secret, which the CLI reads from environment variables or `--client-id` and `--client-secret`.

<figure><img src="../../../.gitbook/assets/image (50).png" alt=""><figcaption><p>BugSplat Versions Page</p></figcaption></figure>

## Additional Resources

{% content-ref url="upload-symbols-with-the-bugsplat-cli.md" %}
[upload-symbols-with-the-bugsplat-cli.md](upload-symbols-with-the-bugsplat-cli.md)
{% endcontent-ref %}

{% content-ref url="upload-symbols-with-symbol-upload.md" %}
[upload-symbols-with-symbol-upload.md](upload-symbols-with-symbol-upload.md)
{% endcontent-ref %}

{% content-ref url="how-to-manually-upload-symbols.md" %}
[how-to-manually-upload-symbols.md](how-to-manually-upload-symbols.md)
{% endcontent-ref %}

{% content-ref url="managing-symbol-storage.md" %}
[managing-symbol-storage.md](managing-symbol-storage.md)
{% endcontent-ref %}

{% content-ref url="source-maps.md" %}
[source-maps.md](source-maps.md)
{% endcontent-ref %}

{% content-ref url="working-with-windows-symbols-in-bugsplat.md" %}
[working-with-windows-symbols-in-bugsplat.md](working-with-windows-symbols-in-bugsplat.md)
{% endcontent-ref %}
