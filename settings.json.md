This is my suggested project's settings which you can modify by your own preferences and put into your project's directory in `.vscode/settings.json`.

Directive `"files.associations"` overrides associations for assembly language sources to this extension _(prevent from mismatches)_ and there are two another important directives, `"editor.colorDecorators"` and `"color-highlight.languages"` which disables color swatches and "pigments" on minimap for hexadecimal values starting with `#` which are common in assembler. 

```json
{
    "editor.tabSize": 8,
    "editor.insertSpaces": false,
    "editor.colorDecorators": false,
    "editor.rulers": [80],
    "files.eol": "\n",

    "files.associations": {
        "*.{a80,asm,inc}": "z80-macroasm"
    },
    "color-highlight.languages": [
        "!z80-macroasm"
    ]
}
```