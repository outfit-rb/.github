# How to ship a Ruby program for several platforms

In this guide you make one folder per platform from a Ruby program and its `Gemfile`, each folder holding the program and a ruby for that platform, ready to zip and give to someone. Before you start, work through [the tutorial](../tutorials/give-a-program-a-ruby.md), in which you put a ruby in a program's folder.

## Make a folder for each platform

On a computer of each platform you ship to, make a folder for the program, and download that platform's ruby into it from [the newest release](https://github.com/outfit-rb/builds/releases/latest). Make each platform's folder on a computer of that platform, since the program's gems for that platform must be installed there too.

<details open>
<summary><strong>macOS (Apple silicon)</strong></summary>

```console
% mkdir -p dist/macos
% curl -L https://github.com/outfit-rb/builds/releases/latest/download/ruby-4.1.0-preview2.macos.tar.gz | tar -xz -C dist/macos
```

</details>

<details>
<summary><strong>Windows (x64), in PowerShell</strong></summary>

```console
PS> mkdir dist\x86_64_windows
PS> curl.exe -LO https://github.com/outfit-rb/builds/releases/latest/download/ruby-4.1.0-preview2.x86_64_windows.tar.gz
PS> tar -xzf ruby-4.1.0-preview2.x86_64_windows.tar.gz -C dist\x86_64_windows
```

</details>

<details>
<summary><strong>Linux (x64)</strong></summary>

```console
$ mkdir -p dist/x86_64_linux
$ curl -L https://github.com/outfit-rb/builds/releases/latest/download/ruby-4.1.0-preview2.x86_64_linux.tar.gz | tar -xz -C dist/x86_64_linux
```

</details>

Each archive holds one folder, `ruby-WORD`, such as `dist/x86_64_linux/ruby-x86_64_linux`; [What a release holds](../reference/releases.md#platforms) lists each platform's word.

## Put the program beside each ruby

Copy your program's files, its `Gemfile`, and its `Gemfile.lock` into each platform's folder.

## Install the gems with each platform's ruby

Install the gems with the ruby the program will run on, on a computer of that platform, so that each gem with a native extension is built for it. In the platform's folder, such as `dist/x86_64_linux`:

<details open>
<summary><strong>macOS (Apple silicon)</strong></summary>

```console
% ruby-macos/bin/bundle config set --local deployment true
% ruby-macos/bin/bundle install
```

</details>

<details>
<summary><strong>Windows (x64), in PowerShell</strong></summary>

```console
PS> .\ruby-x86_64_windows\bin\bundle config set --local deployment true
PS> .\ruby-x86_64_windows\bin\bundle install
```

</details>

<details>
<summary><strong>Linux (x64)</strong></summary>

```console
$ ruby-x86_64_linux/bin/bundle config set --local deployment true
$ ruby-x86_64_linux/bin/bundle install
```

</details>

Bundler installs the gems into the folder's `vendor/bundle`, and records that in the folder's `.bundle/config`, so the gems are in the folder wherever you move it.

RubyGems installs a gem without a native extension the same way everywhere. It compiles a gem with a native extension, or downloads a precompiled one, for the platform of the ruby that runs it, so only a ruby of that platform can load the extension. [About native gems and platforms](../explanation/native-gems-and-platforms.md) explains why, and [How to install a gem that has a native extension](install-a-native-gem.md) covers what compiling needs, and what a compiled extension needs where you ship it.

## Start the program with its ruby

Give each folder a way to start the program with the ruby beside it. Each start script runs `main.rb`; if you start your program by running another file, put that file's name in place of `main.rb`. Save the script in the platform's folder:

<details open>
<summary><strong>macOS (Apple silicon)</strong></summary>

`start`, made executable with `chmod +x start`:

<!-- SPDX-SnippetBegin -->
<!-- SPDX-License-Identifier: MIT-0 -->
<!-- SPDX-SnippetCopyrightText: 2026 setdef -->
```sh
#!/bin/sh
here="$(cd "$(dirname "$0")" && pwd)"
BUNDLE_GEMFILE="$here/Gemfile" exec "$here/ruby-macos/bin/ruby" -rbundler/setup "$here/main.rb" "$@"
```
<!-- SPDX-SnippetEnd -->

</details>

<details>
<summary><strong>Windows (x64), in PowerShell</strong></summary>

`start.cmd`:

<!-- SPDX-SnippetBegin -->
<!-- SPDX-License-Identifier: MIT-0 -->
<!-- SPDX-SnippetCopyrightText: 2026 setdef -->
```bat
@echo off
set "BUNDLE_GEMFILE=%~dp0Gemfile"
"%~dp0ruby-x86_64_windows\bin\ruby.exe" -rbundler/setup "%~dp0main.rb" %*
```
<!-- SPDX-SnippetEnd -->

For a program that opens windows of its own and no console, use `rubyw.exe` in place of `ruby.exe`.

</details>

<details>
<summary><strong>Linux (x64)</strong></summary>

`start`, made executable with `chmod +x start`:

<!-- SPDX-SnippetBegin -->
<!-- SPDX-License-Identifier: MIT-0 -->
<!-- SPDX-SnippetCopyrightText: 2026 setdef -->
```sh
#!/bin/sh
here="$(cd "$(dirname "$0")" && pwd)"
BUNDLE_GEMFILE="$here/Gemfile" exec "$here/ruby-x86_64_linux/bin/ruby" -rbundler/setup "$here/main.rb" "$@"
```
<!-- SPDX-SnippetEnd -->

</details>

The script finds the folder it's in, wherever someone unpacked it, and runs `main.rb` with the ruby and the gems beside it.

## Keep the notices

Each ruby's `notices/` folder holds the licenses of Ruby and of every library in it. Ship it with the ruby, as [How to keep a ruby's notices when you ship it](keep-the-notices.md) says.
