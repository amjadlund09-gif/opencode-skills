---
name: dex2rs
description: Convert selected Android APK/DEX methods into Rust/JNI native code using the dex2rs CLI tool. Use when protecting, obfuscating, or compiling Dalvik bytecode methods to native .so libraries, or generating Rust crates from APKs/DEXs.
---

# dex2rs — Dalvik Bytecode to Rust/JNI AOT Compiler

`dex2rs` converts selected methods of an Android `APK` or `DEX` into Rust native code, compiles them with `cargo ndk` into `lib<name>.so`, patches the DEX with native stubs and a loader hook, and repacks + signs the APK.

## Prerequisites
- `dex2rs` binary on `PATH` (or `$HOME/.local/bin/dex2rs`).
- For full builds (compiling `.so`): `cargo`, `cargo-ndk`, Android NDK (`ANDROID_NDK_HOME`), Rust Android targets (e.g., `aarch64-linux-android`), and `java` (for `apksigner.jar`).
- For source-only generation (`-b` / `--no-build`): only `dex2rs` is required.

## Common Commands

```bash
# 1. Standard convert, build, patch, and sign
dex2rs -i app.apk -o app-converted.apk -f filter.txt

# 2. Protected build (obfuscate strings/names, RegisterNatives, deflate libs, arm64-v8a only)
dex2rs -i app.apk -o app-protected.apk -f filter.txt \
       -p -d -C -k --abis arm64-v8a --opt-level z

# 3. Generate Rust crate sources only (no NDK build)
dex2rs -i app.apk -f filter.txt -b -e out/project -z out/project.zip

# 4. Pack a prebuilt library from out/project/libs/ without rebuilding
dex2rs -i app.apk -o app-protected.apk -f filter.txt -b -e out/project

# 5. Custom library name and loader class
dex2rs -i app.apk -o app-protected.apk -f filter.txt -l mylib \
       -r -c com.example.Loader -k --abis arm64-v8a,armeabi-v7a
```

## Key Options
- `-i, --input <PATH>`: Input `.apk` or `.dex`
- `-o, --output <PATH>`: Output path (`output.apk` / `output.zip` by default)
- `-f, --filter <PATH>`: Filter file specifying which methods to convert
- `-p, --obfuscate`: Encrypt string constants and reflection class/field/method names
- `-d, --dynamic-register`: Export natives via `RegisterNatives` instead of JNI symbols
- `-c, --custom-loader <CLASS>`: Dotted loader class name (default `amimo.dcc.DccApplication`)
- `-r, --force-custom-loader`: Install loader class even if the app already has an `Application` class
- `-l, --lib-name <NAME>`: Output `lib<NAME>.so` and load `<NAME>` (default `stub`)
- `-e, --source-dir <DIR>`: Directory for generated Rust crate
- `-b, --no-build`: Pack existing `libs/` or emit sources only (no NDK build)
- `-z, --project-archive <ZIP>`: Zip path for `-b` source-only runs
- `-k, --force-keep-libs`: Build exact ABIs in `--abis`, ignoring APK's existing ABIs
- `-C, --compress-libs`: Deflate `lib/**/*.so` and set `extractNativeLibs="true"`
- `--abis <LIST>`: Comma-separated ABIs (`arm64-v8a,armeabi-v7a,x86_64,x86`)
- `--opt-level <z|3>`: Rust optimization level (`z` default)

## Filter File (`filter.txt`)
One regex per line matching `class_descriptor;method_name` (or full signature). Exclusions start with `!` and are checked first:

```text
com/example/app/.*;.*          # convert all methods in package
!com/example/app/Keep;.*       # exclude Keep class
```
