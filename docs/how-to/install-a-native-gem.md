# How to install a gem that has a native extension

A gem with a native extension holds code in C, C++, or Rust that has to become machine code for the ruby that loads it, such as `pg` (C), a gem that wraps a C++ library, or `ratatui_ruby` (Rust). In this guide you install one into an Outfit ruby, and see what each language needs when RubyGems compiles it.

## Install it with the ruby that will load it

Install the gem with the ruby that will load it, on a computer of that ruby's platform:

<details open>
<summary><strong>macOS (Apple silicon)</strong></summary>

```console
% ruby-macos/bin/gem install ratatui_ruby
```

</details>

<details>
<summary><strong>Windows (x64), in PowerShell</strong></summary>

```console
PS> .\ruby-x86_64_windows\bin\gem install ratatui_ruby
```

</details>

<details>
<summary><strong>Linux (x64)</strong></summary>

```console
$ ruby-x86_64_linux/bin/gem install ratatui_ruby
```

</details>

With Bundler, run the ruby's `bin/bundle install` the same way.

## Precompiled, or compiled for you

RubyGems takes one of two forms of the gem:

- **Precompiled for the ruby's platform,** when the gem's authors publish one. Nothing is compiled, and you don't need a compiler. `ratatui_ruby` 1.5.2, for example, is published precompiled for `arm64-darwin`, `x86_64-linux`, and `x64-mingw-ucrt`, so RubyGems installs it that way for the macOS, x86_64 glibc Linux, and x64 Windows rubies.
- **Compiled from source,** for every other platform, such as ARM64 Linux, musl Linux, and ARM64 Windows for `ratatui_ruby`. RubyGems runs the gem's build, against the headers in the ruby's `include/` and the settings in its `rbconfig.rb`, with the compilers on your computer.

To see which form RubyGems will install for a ruby, without installing anything, add `--explain`: `ruby-x86_64_linux/bin/gem install ratatui_ruby --explain` lists the gem with its platform, such as `ratatui_ruby-1.5.2-x86_64-linux`, or without one, such as `ratatui_ruby-1.5.2`, for the source.

Either form of a gem, with an extension in C, C++, or Rust, loads in the default ruby and in the opt-in ruby, given what the extension needs from the computer that [When you ship a compiled extension](#when-you-ship-a-compiled-extension) lists.

## What compiling needs

| Extension in | macOS | Linux | Windows |
| - | - | - | - |
| C | Xcode's command-line tools: run `xcode-select --install` once | the system's GCC and `make`, such as Debian's `build-essential` | MSYS2's UCRT64 toolchain on x64, or CLANGARM64 on ARM64, with its `bin` first on `PATH` |
| C++ | the same as C | the same as C, with the system's `g++` | the same as C; x64 uses the toolchain's `g++` |
| Rust | Rust, 1.75 or later for gems built with rb-sys, through [rustup](https://rustup.rs), and Xcode's command-line tools for clang | Rust, as on macOS, and clang with libclang and its headers, such as Debian's `clang` and `libclang-dev` | On x64, MSYS2's UCRT64 toolchain as for C, its `mingw-w64-ucrt-x86_64-clang` package, and `LIBCLANG_PATH` set to its `ucrt64\bin`; with no Rust on `PATH`, rb-sys installs Rust's `x86_64-pc-windows-gnu` toolchain itself, as [Compile a Rust gem on x64 Windows](#compile-a-rust-gem-on-x64-windows) shows |

For a gem whose extension uses a system library, such as `pg` with libpq, you also need that library's development files, as with any Ruby.

## Compile a Rust gem on x64 Windows

rb-sys compiles a Rust extension for `x64-mingw-ucrt` with Rust's `x86_64-pc-windows-gnu` target, linked by MSYS2's UCRT64 `gcc`, and generates its bindings to Ruby with libclang. This example compiles `commonmarker` 3.0.1 from source into an x64 Outfit ruby. Install clang in an MSYS2 UCRT64 shell, then compile in PowerShell with `LIBCLANG_PATH` set to the folder that holds `libclang.dll`:

```console
$ pacman -S --needed mingw-w64-ucrt-x86_64-clang
```

```console
PS> $env:PATH = "C:\msys64\ucrt64\bin;$env:PATH"
PS> $env:LIBCLANG_PATH = "C:\msys64\ucrt64\bin"
PS> .\ruby-x86_64_windows\bin\gem install commonmarker -v 3.0.1 --platform ruby
```

`--platform ruby` takes the gem's source, whatever precompiled forms it has. rb-sys installs Rust, and builds the extension, in folders under the gem's, so [keep the ruby's folder short](#keep-paths-under-260-characters-on-windows).

The clang package brings GCC with it, so it also installs the toolchain that the table lists for C. clang-sys, which finds libclang for rb-sys, searches `C:\MSYS*\MinGW*\lib` and not `ucrt64\bin`, so without `LIBCLANG_PATH` the build stops with `Unable to find libclang`. Replace `C:\msys64` with the folder of your MSYS2.

## Keep paths under 260 characters on Windows

Windows' `MAX_PATH` is 260 characters, and the tools that build a Rust extension, such as MSYS2's `dlltool.exe`, fail on a path that long. Windows' `LongPathsEnabled` setting doesn't change that. RubyGems builds a gem's extension in the gem's folder, which is inside the ruby's folder, under `lib\ruby\gems`, so a ruby unpacked deep in a folder tree fails the build. With `commonmarker` 3.0.1 the failure is:

```text
dlltool.exe: Can't open def file: C:\...\ext\commonmarker\target\release\build\windows-sys/763e495d421606ea\out\rustcPj5ORi\api-ms-win-core-file-fromapp-l1-1-0.dll_imports.def
```

That file's path is the ruby's folder plus 181 characters. A ruby in a folder of 70 characters compiled `commonmarker`, and one in a folder of 79 failed on a path of exactly 260. A ruby in a folder of 110 characters or more fails earlier, with `The directory name is invalid. (os error 267)` or `The system cannot find the path specified. (os error 3)` from `rustc.exe`. A gem with a longer name than `commonmarker` needs a shorter folder.

Keep the paths short in either of two ways. Unpack the ruby into a short folder, such as `C:\rb`, and run its `gem` from there:

```console
PS> C:\rb\ruby-x86_64_windows\bin\gem install commonmarker -v 3.0.1 --platform ruby
```

Or leave the ruby where it is, and set `GEM_HOME` to a short folder, in every PowerShell session that installs a gem or runs a program that loads it:

```console
PS> $env:GEM_HOME = "C:\gems"
PS> .\ruby-x86_64_windows\bin\gem install commonmarker -v 3.0.1 --platform ruby
```

## When you ship a compiled extension

A compiled extension can need libraries of the computer you compiled it on, which the computer you ship to may not have:

| Extension in | macOS | Linux | Windows |
| - | - | - | - |
| C | macOS's libraries | the system's C library | the UCRT, part of Windows; and for an extension compiled against MSYS2's zlib or libffi, `libz-1.dll` or `libffi-8.dll`, which the ruby includes in `bin\` |
| C++ | the same as C, with macOS's C++ runtime, `libc++` | the same as C, with the system's C++ runtime, `libstdc++`, at least as new as the one you compiled with | on x64, GCC's C++ runtime, unless the extension has it linked in, as [How to make a C++ gem run on other Windows computers](ship-cpp-gems-to-windows.md) shows; on ARM64, LLVM's C++ runtime, which the ruby includes |
| Rust | the Rust standard library is linked into the extension | the Rust standard library is linked into the extension | the Rust standard library is linked into the extension |

On x64 Windows, an extension that imports GCC's C++ runtime, such as `libstdc++-6.dll`, loads on the computer that compiled it when MSYS2's `ucrt64\bin` is on `PATH`. An Outfit ruby doesn't search for an installed MSYS2 itself, as RubyInstaller's ruby does. Every other computer, such as a player's computer running a game, has no MSYS2, so it needs what [How to make a C++ gem run on other Windows computers](ship-cpp-gems-to-windows.md) says.

## When a Rust gem doesn't compile

- **`Unable to find libclang`:** rb-sys generates its bindings to Ruby with clang. Install clang, as the table says, or set `LIBCLANG_PATH` to the folder that holds `libclang.so`, or `libclang.dll` on Windows. clang's headers have to be there too: with only libclang's library, the build fails with `'stdarg.h' file not found`.
- **`dlltool.exe: Can't open def file`, `The directory name is invalid`, or `The system cannot find the path specified` on Windows:** a path in the build reaches 260 characters. [Keep paths under 260 characters on Windows](#keep-paths-under-260-characters-on-windows).
- **`field has incomplete type` in `rb-sys`'s `wrapper.h`:** the gem's version of rb-sys predates the ruby's version of Ruby. Install a newer release of the gem, or a precompiled one.
