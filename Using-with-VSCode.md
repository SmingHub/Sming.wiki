[Visual Studio Code](https://code.visualstudio.com/) is free (as in "free beer", and they claim the code is Open Source) code editor for Windows, Linux and Mac. While not as sophisticated in C/C++ support as full featured Visual Studio, it already has some official support with [C/C++ extension from Microsoft](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools). For easier integration make sure you have both `ESP_HOME` and `SMING_HOME` exported in your working environment.

## Software involved
* [Visual Studio Code](https://code.visualstudio.com/)
* [C/C++ extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools)
* [RunOnSave extension](https://marketplace.visualstudio.com/items?itemName=emeraldwalk.RunOnSave)
* [C++ Intellisense extension](https://marketplace.visualstudio.com/items?itemName=austin.code-gnu-global)
* [GNU Global](https://www.gnu.org/software/global/)

## Easy way
* install VS Code, extensions and tools
* clone project skeleton using https://github.com/zgoda/sming-skel.git as source
* remove unwanted bits
* update paths configuration in `${workspaceRoot}/.vscode/c_cpp_properties.json` - should already work out of the box with Linux providing you have `ESP_HOME` and `SMING_HOME` properly exported

## Step by step
* install VS Code, extensions and tools
* update paths configuration in `${workspaceRoot}/.vscode/c_cpp_properties.json` so the list includes toolchain include path (`${ESP_HOME}/xtensa-lx106-elf/xtensa-lx106-elf/include`), Sming framework include paths (`${SMING_HOME}` and `${SMING_HOME}/system/include`) and possibly your project additional paths (eg. `${workspaceRoot}/lib`)
* define RunOnSave task in your `${workspaceRoot}/.vscode/settings.json` (create file if does not exist) to regenerate GNU Global database on every save, eg:
```json
{
  "emeraldwalk.runonsave": {
    "commands": [
      {
        "match": "\\.(c|cpp|h|hpp)$",
        "isAsync": true,
        "cmd": "gtags ${workspaceRoot}"
      }
    ]
  }
}
```
* create file `${workspaceRoot}/.vscode/tasks.json` and define tasks you want to run from command palette, eg minimal set:
```json
{
  "version": "0.1.0",
  "command": "make",
  "isShellCommand": true,
  "showOutput": "always",
  "echoCommand": true,
  "suppressTaskName": true,
  "tasks": [
    {
      "taskName": "Build",
      "isBuildCommand": true
    },
    {
      "taskName": "Clean",
      "args": [
        "clean"
      ]
    },
    {
      "taskName": "Flash",
      "args": [
        "flash"
      ]
    }
  ]
}
```
* add tools and binary artifacts to `.gitignore`, eg:
```
out

# development tools
.vscode
GTAGS
GRTAGS
GPATH
```