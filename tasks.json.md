This is (my 😊) build task for SjASMPlus macro-assembler which you can modify by your own and put into your project's directory in `.vscode/tasks.json`.

Most important section for you will be `"args"` where you should put your entry assembly file and output listing file.

```json
{
    "version": "2.0.0",
    "tasks": [
        {
            "label": "SjASMPlus",
            "type": "shell",
            "command": "sjasmplus",
            "options": {
                "cwd": "${workspaceFolder}"
            },
            "args": [
                "--nologo",
                "--lst=output.lst",
                "%ENTRYFILE%.asm"
            ],
            "windows": {
                "command": "sjasmplus.exe",
                "options": {
                    "shell": {
                        "executable": "C:\\WINDOWS\\System32\\cmd.exe",
                        "args": ["/d", "/c"]
                    }
                }
            },
            "group": {
                "kind": "build",
                "isDefault": true
            },
            "isBackground": false,
            "presentation": {
                "echo": false,
                "reveal": "silent",
                "focus": false,
                "panel": "shared"
            },
            "problemMatcher": "$errmatcher-sjasmplus"
        }
    ]
}
```