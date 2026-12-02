# Comments only

![Comments only logo](./logo.png)

A light VS Code theme that highlights comments in green and gives ordinary code a single foreground color. It is based on the [Comments-only color scheme for Sublime Text](https://github.com/cyevgeniy/sublime-comments-only).

## Build the VSIX

With Node.js 22 or later, run this from the repository root.

```sh
npx --yes --package @vscode/vsce vsce package
```

The command creates `comments-only-0.0.1.vsix` in the repository root.

## Install from a VSIX

1. In VS Code, run **Extensions: Install from VSIX…** and select the package.
2. Open the Color Theme picker and select **Comments only**.

## Try it locally

1. Open this repository in VS Code and press F5 to launch an Extension Development Host.
2. In the new window, open the Color Theme picker and select **Comments only**.
