# Visual Studio Code Plugin

The DevSkim VS Code plugin is written in TypeScript running on Node.js, and implemented in two parts: a client that handles the integration and interaction with VS Code, and an out-of-process server that handles the analysis. This allows for process intensive analysis while preserving responsiveness of the IDE.  

A primer for VS Code language servers can be found at <https://code.visualstudio.com/docs/extensions/example-language-server> and a primer on the protocol between the language server and client can be found at <https://microsoft.github.io/language-server-protocol/specification>.

## Running DevSkim in VS Code

The DevSkim VS Code plugin can be installed from the [VS Code Extension Marketplace](https://marketplace.visualstudio.com/items?itemName=MS-CST-E.vscode-devskim). In VS Code, launch the Quick Open bar (Ctrl + P), and run the following command:

    ext install ms-cst-e.vscode-devskim

This will install the DevSkim plugin in:

- **Windows:** %USERPROFILE%\.vscode\extensions\vscode-devskim
- **Mac/Linux:** $HOME/.vscode/extensions/vscode-devskim

The rules directory within the install location contains the JSON based rules definitions used by DevSkim to find and fix security issues. DevSkim will by default run any rules located in the rules/default (rules that ship with DevSkim) and rules/custom (for users to add their own rules) folders. By default, only fairly high confidence, high severity rules are enabled. The DevSkim plugin settings contain optional configurations to include additional rules for Low Severity, Defense-in-Depth, and Manual Review.

## Getting Started with Development

1. Install the TypeScript compiler
2. Clone the DevSkim repository
3. Navigate to the DevSkim-VSCode-Plugin folder from a command line, and run the following commands:
    
    > npm install
    > cd client
    > code .
    > cd ../server
    > code .

This will install all of the dependencies and launch a VS Code instance for each component. Once up and running hit "ctrl+shift+b" (command+shift+b on the Mac) in the server project to build the server. The build script automatically copies the compiled server components into ../client/server, as the client needs a copy of server in order to function. Switch to the client VS Code instance, build it as well, and launch it (F5). This will run the DevSkim plugin in a new instance of VS Code set up to debug extensions.

Additionally, it is necessary to copy the rules folder into the client directory. This directory contains all of the rules that DevSkim runs against the file it is analyzing.
