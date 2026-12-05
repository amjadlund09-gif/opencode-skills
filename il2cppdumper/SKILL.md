---
name: il2cppdumper
description: Extract classes, methods, fields, and metadata from Unity IL2CPP binaries (libil2cpp.so + global-metadata.dat) using the il2cppdumper C++ CLI tool. Generates dump.cs, il2cpp.h, script.json, stringliteral.json, and DummyDll/.
---

# Il2CppDumper (C++17 port)

`il2cppdumper` extracts class, field, and method information from Unity IL2CPP binaries (`global-metadata.dat` + executable such as `libil2cpp.so`) and generates readable dump files without requiring .NET.

## Prerequisites
- `il2cppdumper` binary on `PATH` (or `$HOME/.local/bin/il2cppdumper`).

## Usage

```bash
il2cppdumper <executable-file> <global-metadata> [output-directory]
```

### Examples

```bash
# Dump into auto-created Dump0/Dump1/... folder in current directory
il2cppdumper libil2cpp.so global-metadata.dat

# Dump into a specific output directory
il2cppdumper libil2cpp.so global-metadata.dat ./dump-out
```

## Outputs
- `dump.cs`: Decompiled C#-style class skeletons with RVA/offset/VA comments
- `il2cpp.h`: C/C++ struct definitions
- `script.json`: Method, string, and metadata addresses for IDA/Ghidra
- `stringliteral.json`: String literal addresses
- `DummyDll/`: Managed dummy DLLs per IL2CPP image

## Notes
- `config.json` is loaded from the current working directory first, then from next to the `il2cppdumper` executable.
- Supports ELF (32/64-bit), PE, Mach-O, Nintendo Switch NSO, and WebAssembly across IL2CPP versions 16–31.
- If auto search fails, it prompts for hex `CodeRegistration` and `MetadataRegistration` addresses.
