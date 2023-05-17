This page describes the build processes for DevSkim version 0.8 or later.

## DevSkim CLI

### Requirements

- An existing installation of the [.NET 7.0 or later SDK](https://dotnet.microsoft.com/).

### How to Build

1. Download or clone a local copy of the DevSkim repository

    `git clone https://github.com/microsoft/DevSkim.git`

2. Navigate to your local repository, and into the `DevSkim-DotNet` folder

    `cd c:\path\to\repos\DevSkim\DevSkim-DotNet`

3. Build the CLI using `dotnet`

    `dotnet build Microsoft.DevSkim.CLI`

4. Run the `devskim` DLL using dotnet

    `dotnet Microsoft.DevSkim.CLI\bin\debug\net7.0\devskim.dll`

## Visual Studio Extension

### Requirements

- An existing installation of the [.NET 7.0 or later SDK](https://dotnet.microsoft.com/).
- [Visual Studio Developer Command Prompt](https://learn.microsoft.com/en-us/visualstudio/ide/reference/command-prompt-powershell)

### How to Build

0. Run the [Visual Studio Developer Command Prompt](https://learn.microsoft.com/en-us/visualstudio/ide/reference/command-prompt-powershell)

1. Download or clone a local copy of the DevSkim repository

    `git clone https://github.com/microsoft/DevSkim.git`

2. Navigate to your local repository, and into the `Microsoft.DevSkim.VisualStudio` folder

    `cd c:\path\to\repos\DevSkim\DevSkim-DotNet\Microsoft.DevSkim.VisualStudio`

3. Build the extension using `msbuild`

    `msbuild Microsoft.DevSkim.VisualStudio.csproj -restore`

4. Extension package is located at:

    `Microsoft.DevSkim.VisualStudio\bin\Debug\Microsoft.DevSkim.VisualStudio.vsix`

### Installation

-  Run (or double-click) the VSIX package for guided installation

## Visual Studio Code Extension

### Requirements

- An existing installation of the [.NET 7.0 or later SDK](https://dotnet.microsoft.com/)
- An existing installation of [Node.js](https://nodejs.org/).

### How to Build
 
1. Download or clone a local copy of the DevSkim repository

    `git clone https://github.com/microsoft/DevSkim.git`

2. Navigate to your local repository, and into the `DevSkim-VsCode-Plugin` folder

    `cd c:\path\to\repos\DevSkim\DevSkim-VsCode-Plugin`

3. Use `npm` to install dependencies

    `npm install`

4. Run the extension packaging script to produce a VSIX package

    `npm run pack-ext`

5. Extension package is located at:

    `DevSkim-VsCode-Plugin\vscode-devskim-0.8.55.vsix`

### Installation

Pick one:
-  Run (or double-click) the VSIX package for guided installation
- Install via [VS Code extension manager](https://code.visualstudio.com/docs/editor/extension-marketplace#_install-from-a-vsix)
- Install via command line using the `code` utility provided by VS Code

    `code --install-extension vscode-devskim-0.8.55.vsix`

## References

- [[Command Line Interface]]
- [[Visual Studio Extension]]
- [[Visual Studio Code Extension]]
