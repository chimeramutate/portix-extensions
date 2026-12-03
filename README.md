# portix-extensions

The list of extensions in the Portix **Store**, like Zed's extension registry. Portix reads [`extensions.json`](extensions.json) and shows each entry under **Extensions → Store**.

## How Portix uses an entry

Each entry gives an extension's id, name, version and description, where to download its package (a `.tar.gz` over https), and the package's **sha256** and size.

When you click **Install**, Portix:

1. downloads the package;
2. installs it only if the size and sha256 match the entry, and the package's id and version match too;
3. shows what the extension adds and what it asks to do, and writes nothing until you agree.

## Add your extension

1. Build it with [portix-extension](https://github.com/chimeramutate/portix-extension), then make the package:

   ```sh
   portix-extension package my-extension --url https://github.com/you/my-extension/releases/download/v0.1.0/my-extension-0.1.0.tar.gz
   ```

2. Upload the `.tar.gz` as a release file at that URL.
3. Open a pull request that adds the printed entry to `extensions.json`, keeping the list sorted by name.

To ship a new version, upload the new package and change `version`, `download`, `sha256` and `size` in your entry.

## Review checklist

- The source repository is public, and the package was built from it.
- Every `[[capabilities]]` in its `extension.toml` is needed. A `process:exec` entry should name exact arguments rather than `**` wherever it can.
- `portix-extension check` passes on the unpacked package.

## Try a list locally

Set `PORTIX_STORE_INDEX` to a local `extensions.json` before starting Portix. In that file, `download` may also be a local path. This works in `--demo` too, which uses no network.
