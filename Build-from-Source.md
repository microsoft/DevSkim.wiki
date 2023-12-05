This page describes the build processes for DevSkim version 0.8 or later.

## DevSkim CLI

### Requirements

- An existing installation of the [.NET 8.0 or later SDK](https://dotnet.microsoft.com/).

### How to Build

#### Via IDE

1. Download or clone a local copy of the DevSkim repository

    `git clone https://github.com/microsoft/DevSkim.git`

2. Navigate to the `DevSkim-DotNet` folder

    `cd DevSkim\DevSkim-DotNet`

3. Open `Microsoft.DevSkim.sln` in your IDE

4. Set `Microsoft.DevSkim.CLI` as your startup project

5. Run / build / debug as desired

#### Via Command Line

1. Download or clone a local copy of the DevSkim repository

    `git clone https://github.com/microsoft/DevSkim.git`

2. Navigate to the `Microsoft.DevSkim.CLI` folder

    `cd DevSkim\DevSkim-DotNet\Microsoft.DevSkim.CLI`

3. Build the CLI using `dotnet`

    `dotnet build`

4. Run the `devskim` DLL using dotnet

    `dotnet bin\debug\net7.0\devskim.dll`

## Visual Studio Extension

### Requirements

- An existing installation of the [.NET 7.0 or later SDK](https://dotnet.microsoft.com/).
- [Visual Studio Developer Command Prompt](https://learn.microsoft.com/en-us/visualstudio/ide/reference/command-prompt-powershell)

### How to Build

#### Via IDE

1. Download or clone a local copy of the DevSkim repository

    `git clone https://github.com/microsoft/DevSkim.git`

2. Navigate to the `DevSkim-DotNet` folder

    `cd DevSkim\DevSkim-DotNet`

3. Open `Microsoft.DevSkim.sln` in your IDE

4. Set `Microsoft.DevSkim.VisualStudio` as your startup project

5. Run / build / debug as desired

#### Via Command Line

0. Run the [Visual Studio Developer Command Prompt](https://learn.microsoft.com/en-us/visualstudio/ide/reference/command-prompt-powershell)

1. Download or clone a local copy of the DevSkim repository

    `git clone https://github.com/microsoft/DevSkim.git`

2. Navigate to the `Microsoft.DevSkim.VisualStudio` folder

    `cd DevSkim\DevSkim-DotNet\Microsoft.DevSkim.VisualStudio`

3. Build the extension using `msbuild`

    `msbuild Microsoft.DevSkim.VisualStudio.csproj -restore`

4. Extension package is located at:

    `Microsoft.DevSkim.VisualStudio\bin\Debug\Microsoft.DevSkim.VisualStudio.vsix`

#### Installation

-  Run (or double-click) the VSIX package for guided installation

## Visual Studio Code Extension

### Requirements

- An existing installation of the [.NET 7.0 or later SDK](https://dotnet.microsoft.com/)
- An existing installation of [Node.js](https://nodejs.org/).

### How to Build

#### Via VS Code

1. Download or clone a local copy of the DevSkim repository

    `git clone https://github.com/microsoft/DevSkim.git`

2. Open the `DevSkim` folder in VS Code

3. Select `Run and Debug` (Ctrl + Shift + D)

4. Select `Clean + Launch VSC Client`

5. Start Debugging (F5)

#### Via Command Line

1. Download or clone a local copy of the DevSkim repository

    `git clone https://github.com/microsoft/DevSkim.git`

2. Navigate to the `DevSkim-VsCode-Plugin` folder

    `cd DevSkim\DevSkim-VsCode-Plugin`

3. Use `npm` to install dependencies

    `npm install`

4. Run the extension packaging script to produce a VSIX package

    `npm run pack-ext`

5. Extension package is located at:

    `DevSkim-VsCode-Plugin\vscode-devskim-0.8.55.vsix`

#### Installation

- Install via [VS Code extension manager](https://code.visualstudio.com/docs/editor/extension-marketplace#_install-from-a-vsix)

    -or-

- Install via command line using the `code` utility provided by VS Code

    `code --install-extension vscode-devskim-0.8.55.vsix`

## References

- [[Command Line Interface]]
- [[Visual Studio Extension]]
- [[Visual Studio Code Extension]]
