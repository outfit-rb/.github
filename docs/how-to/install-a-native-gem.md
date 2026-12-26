# How to install a gem with a native extension

This guide shows you how to install a gem that has code in C, C++, or Rust into one of Outfit's rubies, on macOS, Linux, or Windows. Some such gems are published compiled. RubyGems compiles the others on your computer, which needs a compiler there. On x86-64 Windows, a Rust gem that uses the library `magnus` 0.9.4 [compiles only with an older ruby](#install-a-gem-that-uses-magnus-on-windows). For an app on a phone, see [How to compile a gem for an iOS app](compile-a-gem-for-ios.md) or [for an Android app](compile-a-gem-for-android.md).

In these commands, `gem` is the one in the ruby's `bin` folder. Put that folder first on your `PATH`, whatever you compile: some build tools, among them the one that most Rust gems use, look for `ruby` there. If you [installed the ruby with mise](install-with-mise.md), mise has done it.

<details>
<summary>macOS</summary>

```console
% export PATH="$PWD/ruby/bin:$PATH"
```

</details>

<details>
<summary>Linux</summary>

```console
$ export PATH="$PWD/ruby/bin:$PATH"
```

</details>

<details>
<summary>Windows</summary>

```console
> $env:PATH = "$PWD\ruby\bin;$env:PATH"
```

</details>

## Find out whether RubyGems has to compile it

Ask RubyGems what it would install:

```console
% gem install tailwindcss-ruby --explain
Gems to install:
  tailwindcss-ruby-4.3.5-arm64-darwin
% gem install nokogiri --explain
Gems to install:
  mini_portile2-2.8.9
  racc-1.8.1
  nokogiri-1.19.7
```

A name that ends in a platform, such as `-arm64-darwin`, is a compiled gem. You can install it, and skip the rest of this guide. A name without one is the source, and if the gem has an extension, RubyGems compiles it.

**If you expected a compiled gem,** its maintainers probably haven't published one for this version of Ruby yet. They compile a gem for the versions of Ruby that exist, and declare the first one it isn't for. nokogiri's compiled gems, for example, declare that they need a Ruby below `4.1.dev`. A preview of Ruby 4.1, and Ruby 4.1 itself, are above that, so RubyGems takes the source on every platform. `ratatui_ruby` 1.5.2 is the same. You can compile the gem, or wait for its next release.

## Install a compiler

<details>
<summary>macOS</summary>

Install Apple's command line tools:

```console
% xcode-select --install
```

</details>

<details>
<summary>Linux</summary>

Install GCC and make.

On Debian and Ubuntu:

```console
$ sudo apt-get install build-essential
```

On Fedora:

```console
$ sudo dnf install gcc gcc-c++ make
```

On Alpine:

```console
$ sudo apk add build-base
```

</details>

<details>
<summary>Windows, on x86-64</summary>

1. Install [MSYS2](https://www.msys2.org) in its usual folder, `C:\msys64`.
2. In its **UCRT64** terminal, install GCC and make:

   ```sh
   pacman -S --needed mingw-w64-ucrt-x86_64-gcc make
   ```

3. In PowerShell, put both on your `PATH`, before you install a gem:

   ```console
   > $env:PATH = "$PWD\ruby\bin;C:\msys64\ucrt64\bin;C:\msys64\usr\bin;$env:PATH"
   ```

The compiled gem doesn't need MSYS2 to run, unless it uses a library that you installed there.

</details>

Then install the gem:

```console
% gem install bcrypt
Building native extensions. This could take a while...
Successfully installed bcrypt-3.1.22
1 gem installed
```

If RubyGems says `You have to install development tools first`, or `No such file or directory - make`, it didn't find the compiler or make.

A ruby has OpenSSL's and libyaml's headers and libraries, so a gem that needs those compiles without more. Any other library a gem needs, such as PostgreSQL's for `pg`, has to be on your computer, and on each computer where the gem runs.

**If GCC says `passing argument 2 of 'rb_range_beg_len' from incompatible pointer type`** on Windows, or the same of another function that takes an `rb_len_t *`, the gem's C code gives Ruby a pointer to a `long`. A `long` is 4 bytes on Windows, and [Ruby's lengths are 8](../reference/rubies.md#string-and-array-lengths-on-windows). Use a version of the gem that passes an `rb_len_t *`, or ask its maintainers for one. Don't turn the error off: Ruby would write 8 bytes into those 4.

## Compile gems again on Windows

If you compiled gems with a Windows ruby of outfit-rb/builds before 0.5.0, and kept them in a folder outside the ruby, such as `GEM_HOME` or a project's `vendor/bundle`, compile them again with the ruby you have now. Ruby loads the old ones without an error, but they [get wrong lengths](../reference/rubies.md#string-and-array-lengths-on-windows) of Strings and Arrays, or crash Ruby.

For a gem in `GEM_HOME`:

```console
> gem pristine bcrypt
```

For all the gems of a project's `Gemfile`:

```console
> bundle pristine
```

`bundle install` isn't enough, since it skips a gem that is already installed. A gem that uses the Rust library `magnus` 0.9.4 [doesn't compile](#install-a-gem-that-uses-magnus-on-windows) with an x86-64 ruby of 0.5.0 or later.

## Install a gem written in Rust

Most Rust gems compile with `rb-sys`, which needs the compiler from [Install a compiler](#install-a-compiler), the library libclang, and Rust. If Rust isn't on your `PATH`, it downloads it into the gem's folder.

<details>
<summary>macOS</summary>

Apple's command line tools have libclang, so there is nothing more to install:

```console
% gem install commonmarker
```

</details>

<details>
<summary>Linux</summary>

Install libclang, and curl, which `rb-sys` downloads Rust with.

On Debian and Ubuntu:

```console
$ sudo apt-get install curl libclang-dev
```

On Fedora:

```console
$ sudo dnf install curl clang-devel
```

On Alpine:

```console
$ sudo apk add curl clang-dev
$ export RUSTFLAGS="-C target-feature=-crt-static"
```

Without `RUSTFLAGS`, Rust links musl into what it makes for Alpine, and stops with `cannot produce cdylib`, since Ruby can't load an extension made that way.

Then install the gem:

```console
$ gem install commonmarker
```

</details>

<details>
<summary>Windows, on x86-64</summary>

1. In MSYS2's **UCRT64** terminal, install its clang, which has libclang:

   ```sh
   pacman -S --needed mingw-w64-ucrt-x86_64-clang
   ```

2. In PowerShell, say where libclang is, since `rb-sys` doesn't look in MSYS2's UCRT64 folder:

   ```console
   > $env:LIBCLANG_PATH = "C:\msys64\ucrt64\bin"
   ```

3. If you have installed Rust with rustup, have `rb-sys` use the toolchain for GCC. The one that rustup installs by default is for Microsoft's compiler, and the gem then fails with ``linking with `link.exe` failed``:

   ```console
   > rustup toolchain install stable-x86_64-pc-windows-gnu
   > $env:RUSTUP_TOOLCHAIN = "stable-x86_64-pc-windows-gnu"
   ```

4. If the gem uses the Rust library `magnus`, as `commonmarker` does, go on to [Install a gem that uses magnus on Windows](#install-a-gem-that-uses-magnus-on-windows). Install any other with `gem install`.

</details>

If the build stops at `Unable to find libclang`, libclang isn't installed, or `LIBCLANG_PATH` doesn't lead to its folder. If it stops at `ruby not found`, the ruby's `bin` folder isn't on your `PATH`.

## Install a gem that uses magnus on Windows

`magnus` is a Rust library for calling Ruby. A gem uses it if `magnus` is among the dependencies in the gem's `Cargo.toml`, and the gem's `Cargo.lock` has the version.

`magnus` 0.9.4 passes lengths to Ruby as a `long`. A `long` is 4 bytes on Windows, and [Ruby's lengths are 8](../reference/rubies.md#string-and-array-lengths-on-windows) in the rubies of outfit-rb/builds 0.5.0 and later. With the x86-64 one, the build stops at type errors in `magnus`'s files.

Wait for a release of the gem with a `magnus` that passes 8-byte lengths, or compile the gem with an older ruby, whose lengths are 4 bytes. `commonmarker` 3.0.1 compiles with the x86-64 ruby of outfit-rb/builds 0.3.2:

1. From [release 0.3.2](https://github.com/outfit-rb/builds/releases/tag/v0.3.2), download the file whose name ends in `.x86_64_windows.tar.gz`, and unpack it.
2. Put that ruby's `bin` folder first on your `PATH`, then MSYS2's folders, as in [Install a compiler](#install-a-compiler).
3. Follow steps 1 to 3 for Windows in [Install a gem written in Rust](#install-a-gem-written-in-rust).
4. Install the gem:

   ```console
   > gem install commonmarker -v 3.0.1
   ```

> [!WARNING]
> Run the gem with that same ruby. Ruby loads an extension compiled for the other length without an error, and the extension then gets wrong lengths, or crashes Ruby. The same happens when the older ruby loads a gem that was published compiled for 8-byte lengths, so install your program's other gems with `gem install --platform ruby`, which takes their source.

The older ruby doesn't have the fixes of later releases.

## Keep a Rust gem's path short on Windows

A Rust gem's build on Windows fails when the path of a file it writes reaches 260 characters, even if you have turned on Windows' long paths. The error is `dlltool.exe`'s, and doesn't mention the length:

```text
Can't open def file
```

The build writes files deep inside the folder where the gem goes. For `commonmarker` 3.0.1, their paths are about 180 characters longer than the path of the ruby's folder, so that path can have some 70 at most. Do one of these:

- Put the ruby in a folder with a short path, such as `C:\words\ruby`. When you have installed the gems, you can move it anywhere.
- Install the gems in a folder with a short path. Set `GEM_HOME` before you install, and again before you run the program:

  ```console
  > $env:GEM_HOME = "C:\gems"
  > gem install commonmarker -v 3.0.1
  ```
