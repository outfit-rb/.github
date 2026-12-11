# About native gems and platforms

Each release holds rubies for each platform rather than one ruby for all of them, and you install a gem with a native extension for each platform too. Both follow from one fact: compiled code runs only on the system and processor it was compiled for.

## Why a ruby is per platform

CRuby is a C program. Its `bin/ruby`, its shared library, and each of its extensions are machine code for one processor (x86_64 or ARM64), in one system's format (Mach-O on macOS and iOS, ELF on Linux and Android, PE on Windows), linked against one system's C library (glibc or musl on Linux). A ruby built for one of those can't run on another, so a program you give to people on Windows and on macOS needs a ruby for each.

Outfit's build compiles each ruby on a computer of its platform, where it can also run Ruby's test suite on the ruby it just compiled. The phones are the exception: Outfit's build compiles their rubies on a computer, with Xcode for iOS and the NDK for Android, and they run only inside an app.

## Why a gem with a native extension is per platform

Most gems are Ruby code, which runs on any ruby: install one with any platform's ruby, and you get the same files. A gem with a native extension, such as `nokogiri`, `pg`, or `bigdecimal`, holds code in C, C++, or Rust that has to become machine code for the ruby that loads it, in one of two ways:

- **Compiled when you install it.** RubyGems runs the gem's `extconf.rb`, which writes a Makefile, and `make` compiles the extension with the computer's compiler, against the headers in the ruby's `include/` and the settings in its `rbconfig.rb`. Only rubies of that platform can load the result.
- **Precompiled by the gem's authors.** A gem's authors can publish a version of it for a platform, such as `x86_64-linux-gnu` or `arm64-darwin`, with the machine code already in it. RubyGems installs that version when its platform matches the ruby's.

So when you ship a program for several platforms, install its gems with each platform's ruby, on a computer of that platform, as you do in [How to ship a Ruby program for several platforms](../how-to/ship-a-program.md). You can copy one platform's installed gems into another platform's folder only when none of them has a native extension.

## Why C++ and Rust extensions need more

An extension in C++ or Rust also needs its language's runtime: the code for exceptions, memory allocation, and the standard library. A Rust extension has Rust's standard library linked into it, so it needs little more from a computer than a C extension does. A C++ extension usually needs its compiler's C++ runtime as a shared library instead: `libc++` on macOS, which every Mac has, and `libstdc++` on Linux, which has to be at least as new as the compiler that built the extension. That's why a ruby on Linux can load a C++ extension on the computer you compiled it on and fail to load it on another. On Windows, a C++ gem loads in both rubies, whether its authors precompiled it or RubyGems compiled it for you; [How to install a gem that has a native extension](../how-to/install-a-native-gem.md) says what compiling one needs.
