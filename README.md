<div align="center">
  <img src="CodeFormatter.png" alt="CodeFormatter Logo" width="128" height="128" />
  <h1>CodeFormatter</h1>
  <p><strong>Fast, Lightweight, Multi-Language Command-Line Code Formatter</strong></p>
  <p>Developed by <strong>Completely Free Tools (CFT)</strong></p>

  <p>
    <img src="https://img.shields.io/badge/.NET-8.0-512BD4?style=flat-square&logo=dotnet" alt=".NET 8.0" />
    <img src="https://img.shields.io/badge/Platform-Windows%20x64-0078D6?style=flat-square&logo=windows" alt="Windows x64" />
    <img src="https://img.shields.io/badge/Engine-Roslyn%20AST-68217A?style=flat-square" alt="Roslyn" />
    <img src="https://img.shields.io/badge/License-MIT-green?style=flat-square" alt="License" />
  </p>
</div>

---

## Overview

**CodeFormatter** is a standalone, single-file command-line utility built on **.NET 8** and **Microsoft Roslyn**. Designed for speed and seamless editor integration (such as **Winc**, VS Code, or custom external tool pipelines), it formats source code across multiple languages while preserving intentional single blank lines and clean structural boundaries.

Unlike aggressive formatters that either strip all readability spacing or leave messy formatting untouched, CodeFormatter enforces balanced spacing, consistent 4-space indentation, sorted `using` directives, and clean block separation.

---

## Key Features

* **Roslyn-Powered C# Engine:** Full AST-based formatting with Allman brace alignment, automatic `using` sorting & deduplication, and clean spacing between fields, properties, constructors, and methods.
* **Multi-Language Support:** Built-in formatters for **C#**, **PHP**, **JavaScript**, **TypeScript**, **HTML**, **CSS**, **JSON**, **XML / XAML / CSPROJ**, **SQL**, and **Python**.
* **Balanced Blank Line Preservation:** Retains single logical blank lines inside methods and between major XML/XAML containers while collapsing redundant multi-line gaps and stripping trailing whitespace.
* **Editor Pipe Support (`stdin` / `stdout`):** Works silently as a stream filter when invoked from code editors (`CodeFormatter.exe < file`), returning pure formatted code on `stdout`.
* **Auto-Detection:** Automatically detects the target language from the `-f:<lang>` flag, file extension, or raw source content.
* **Single-File Portable Executable:** Compiles into a lightweight, zero-config `CodeFormatter.exe`.

---

## Formatting Rules Matrix

| Feature | C# | XAML / XML / HTML | PHP / JS / TS / CSS | SQL / Python / JSON |
| :--- | :---: | :---: | :---: | :---: |
| **Preserve Single Logical Blank Lines** | Yes | Yes | Yes | Yes |
| **Collapse 2+ Consecutive Blank Lines** | Yes | Yes | Yes | Yes |
| **Clean Leading/Trailing Block Padding** | Yes | Yes | Yes | Yes |
| **Single Blank Line Between Major Blocks** | Class / Method / Field | Sibling Blocks | Function / Selector | Statements (`;`) |
| **4-Space Indentation Standard** | Yes | Yes | Yes | Yes |

---

## Supported Languages

| Flag (`-f:<lang>`) | Language / Format | File Extensions | Formatting Highlights |
| :--- | :--- | :--- | :--- |
| `-f:cs` | **C#** | `.cs` | Roslyn AST formatting, `using` sorting, Allman braces, structural member spacing |
| `-f:php` | **PHP** | `.php` | Mixed HTML & `<?php ... ?>` block formatting, 4-space indentation, chain alignment |
| `-f:js` / `-f:ts` | **JavaScript / TypeScript** | `.js`, `.ts` | Brace alignment, control keyword spacing, string/template literal protection |
| `-f:html` | **HTML** | `.html`, `.htm` | Hierarchical tag indentation + embedded `<script>` & `<style>` formatting |
| `-f:css` | **CSS** | `.css`, `.scss` | Selector block spacing, property indentation, colon spacing |
| `-f:json` | **JSON** | `.json` | Comment-tolerant parsing with 4-space indented output |
| `-f:xml` | **XML / XAML / MSBuild** | `.xml`, `.xaml`, `.csproj`, `.config`, `.svg` | Clean 4-space hierarchy while preserving blank lines between major blocks |
| `-f:sql` | **SQL** | `.sql` | Clause capitalization (`SELECT`, `FROM`, `WHERE`, `JOIN`) and multi-statement separation |
| `-f:py` | **Python** | `.py` | Trailing whitespace removal and blank line normalization without breaking indentation |

---

## Installation & Build

### Option 1: Download Prebuilt Binary
Download `CodeFormatter.exe` from the **Releases** page, place it in a permanent folder (e.g., `C:\Tools\CodeFormatter\`), and add that folder to your Windows **PATH** environment variable.

### Option 2: Build from Source
Requires **.NET 8.0 SDK**:

```bash
git clone [https://github.com/cftsoftworks/CodeFormatter.git](https://github.com/cftsoftworks/CodeFormatter.git)
cd CodeFormatter
dotnet publish -c Release -r win-x64 --self-contained false -p:PublishSingleFile=true -o ./publish
```

---

## Usage

### Format a Single File
```bash
CodeFormatter Program.cs
```

### Force a Specific Language Formatter
```bash
CodeFormatter -f:php index.php
CodeFormatter -f:xml MainWindow.xaml
```

### Format an Entire Project Directory (Recursive)
Automatically skips `bin`, `obj`, `.git`, `.vs`, `node_modules`, and `vendor` folders:
```bash
CodeFormatter "D:\Projects\MyApplication"
```

### Editor Piping (`stdin` -> `stdout`)
```bash
CodeFormatter -f:json < config.json
```

### Display Help & Version Info
```bash
CodeFormatter --help
```

---

## Winc Editor Integration

To integrate **CodeFormatter** into **Winc** as an external formatting command:

1. Open Winc's **External Tools / Commands** settings.
2. Set the command to:
   ```text
   CodeFormatter.exe
   ```
   *(Or specify the explicit language flag such as `CodeFormatter.exe -f:cs`, `CodeFormatter.exe -f:php`, or `CodeFormatter.exe -f:xml`.)*
3. Enable standard input/output redirection so Winc pipes the active buffer to `CodeFormatter.exe` and replaces it with the formatted output.

---

## Windows Context Menu Integration (Optional)

Save the following as `Add_CodeFormatter_ContextMenu.reg` and double-click it to format `.cs` files or entire folders directly from Windows Explorer (adjust the path if needed):

```reg
Windows Registry Editor Version 5.00

[HKEY_CURRENT_USER\Software\Classes\SystemFileAssociations\.cs\shell\CodeFormatter]
@="Format Code (CodeFormatter)"
"Icon"="C:\\Tools\\CodeFormatter\\CodeFormatter.exe,0"

[HKEY_CURRENT_USER\Software\Classes\SystemFileAssociations\.cs\shell\CodeFormatter\command]
@="\"C:\\Tools\\CodeFormatter\\CodeFormatter.exe\" \"%1\""

[HKEY_CURRENT_USER\Software\Classes\Directory\shell\CodeFormatter]
@="Format All Code Files (CodeFormatter)"
"Icon"="C:\\Tools\\CodeFormatter\\CodeFormatter.exe,0"

[HKEY_CURRENT_USER\Software\Classes\Directory\shell\CodeFormatter\command]
@="\"C:\\Tools\\CodeFormatter\\CodeFormatter.exe\" \"%1\""
```

---

## License

Released as free and open-source software under the **MIT License** by **Completely Free Tools (CFT)**.
