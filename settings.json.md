This is my suggested project's settings which you can modify by your own preferences and put into your project's directory in `.vscode/settings.json`.

Directive `"files.associations"` overrides associations for assembly language sources to this extension _(prevent from mismatches)_ and there are two another important directives, `"editor.colorDecorators"` which disables color swatches and "pigments" on minimap for hexadecimal values starting with `#` which are common in assembler. 

```json
{
    "[z80-macroasm]": {
        "editor.tabSize": 8,
        "editor.insertSpaces": false,
        "editor.colorDecorators": false,
        "editor.rulers": [80],
        "files.eol": "\n",
    },

    "z80-macroasm.files.include": "**/*.{a80,asm,inc,a}",
    "z80-macroasm.seekSymbolsThroughWorkspace": false,
    "z80-macroasm.format.baseIndent": 2,
    "z80-macroasm.format.controlIndent": 1,
    "z80-macroasm.format.whitespaceAfterInstruction": "auto",
    "z80-macroasm.format.spaceAfterArgument": false,
    "z80-macroasm.format.uppercaseKeywords": false,
    "z80-macroasm.format.bracketType": "round",
    "z80-macroasm.format.colonAfterLabels": "no-change",
    "z80-macroasm.format.splitInstructionsByColon": true,

    "files.associations": {
        "*.{a80,asm,inc}": "z80-macroasm"
    },
}
```