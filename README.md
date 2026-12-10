# Comments only

![Comments only logo](./images/icon.png)

Light and dark VS Code themes that highlight comments in green and give ordinary code a single foreground color. They are based on the [Comments-only color scheme for Sublime Text](https://github.com/cyevgeniy/sublime-comments-only).

## Build the VSIX

With Node.js 22 or later, run this from the repository root.

```sh
npx --yes --package @vscode/vsce vsce package
```

The command creates `comments-only-<version>.vsix` in the repository root, using the `version` from `package.json`.

## Install from a VSIX

1. In VS Code, run **Extensions: Install from VSIX…** and select the package.
2. Open the Color Theme picker and select **Comments only** or **Comments only Dark**.

## Publish to the Visual Studio Marketplace

1. Sign in to the [Marketplace publisher portal](https://marketplace.visualstudio.com/manage). Create a publisher if you need one and copy its publisher ID.
2. Save a 256 × 256 PNG named `icon.png` in the repository root. The Marketplace uses this square icon for the listing, and the README uses `logo.png` as its banner.
3. Add `publisher` and `icon` as top-level fields in `package.json`, replacing `YOUR_PUBLISHER_ID` with the ID from step 1.

   ```json
   {
     "publisher": "YOUR_PUBLISHER_ID",
     "icon": "icon.png"
   }
   ```

4. For an update, increase `version` in `package.json`. Follow [Build the VSIX](#build-the-vsix) to create a fresh package, then follow [Install from a VSIX](#install-from-a-vsix) to verify that the icon appears in the Extensions view and that **Comments only** can be selected in the Color Theme picker.
5. In the publisher portal, select your publisher. For the first release, choose **New extension → Visual Studio Code** and upload the new VSIX. For an update, select **Comments only** and upload the new VSIX from its management page.
6. After Marketplace validation finishes, open the public listing at `https://marketplace.visualstudio.com/items?itemName=YOUR_PUBLISHER_ID.comments-only` with your publisher ID and verify the icon and version.

See the [VS Code publishing guide](https://code.visualstudio.com/api/working-with-extensions/publishing-extension) for more information about the publisher portal.

## Try it locally

1. Open this repository in VS Code and press F5 to launch an Extension Development Host.
2. In the new window, open the Color Theme picker and select **Comments only** or **Comments only Dark**.
