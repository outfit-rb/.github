# How to package a program for macOS, Linux, and Windows

This guide shows you how to make one download for each system from one computer, with a ruby for that system in each. The computer that makes them can be a Mac or a Linux PC.

It works for a program whose gems are all written in Ruby. A gem with a native extension is compiled for one platform, so package a program that needs one on a computer of each platform; [How to install a gem with a native extension](install-a-native-gem.md) says what that computer needs.

The example is a program named `words`, in a folder of the same name, that takes its gems from a `Gemfile`. If your gems are in a gemspec or you have none, change the first section to fit.

## Put the gems in the program's folder

Use a ruby of the same version as the ones you will package, since Ruby keeps gems in a folder named for its version. [Install one with mise](install-with-mise.md), or [unpack one](../tutorials/give-a-program-a-ruby.md#put-a-ruby-beside-it). With it, run this beside the `Gemfile`:

```sh
bundle install --standalone
```

Bundler puts every gem in the folder `bundle`. Have your program load them from there, whichever computer it is on, with this line above its first `require`:

<!-- SPDX-SnippetBegin
SPDX-SnippetCopyrightText: 2026 setdef
SPDX-License-Identifier: MIT-0 -->
```ruby
require_relative "bundle/bundler/setup"
```
<!-- SPDX-SnippetEnd -->

## Write the launchers

Each launcher clears `RUBYOPT` and `RUBYLIB`, since a person who uses Ruby may have set them for another ruby. The one for macOS and Linux also follows symbolic links, so a person can start your program through a link in a folder on their `PATH`.

For macOS and Linux, save this as `words`, and run `chmod +x words`:

<!-- SPDX-SnippetBegin
SPDX-SnippetCopyrightText: 2026 setdef
SPDX-License-Identifier: MIT-0 -->
```sh
#!/bin/sh
unset RUBYOPT RUBYLIB
here="$(dirname "$(readlink -f "$0")")"
exec "$here/ruby/bin/ruby" "$here/words.rb" "$@"
```
<!-- SPDX-SnippetEnd -->

For Windows, save this as `words.cmd`:

<!-- SPDX-SnippetBegin
SPDX-SnippetCopyrightText: 2026 setdef
SPDX-License-Identifier: MIT-0 -->
```bat
@echo off
setlocal
set RUBYOPT=
set RUBYLIB=
"%~dp0ruby\bin\ruby.exe" "%~dp0words.rb" %*
```
<!-- SPDX-SnippetEnd -->

If a windowed program shouldn't open a console on Windows, start it with `rubyw.exe`, in the same folder as `ruby.exe`.

## Make a package for each platform

Save this as `package.sh`. In `archives`, keep the platforms you want, from [the list of every platform's files](../reference/releases.md#platforms). In the first `cp`, name your program's files.

<!-- SPDX-SnippetBegin
SPDX-SnippetCopyrightText: 2026 setdef
SPDX-License-Identifier: MIT-0 -->
```sh
#!/bin/sh
# Makes dist/words-PLATFORM.tar.gz, or .zip for Windows.
set -eu
release=https://github.com/outfit-rb/builds/releases/download/v0.5.3/
archives="
  ruby-4.1.0-preview2.macos.tar.gz
  ruby-4.1.0-preview2.x86_64_linux.tar.gz
  ruby-4.1.0-preview2.arm64_linux.tar.gz
  ruby-4.1.0-preview2.x86_64_windows.tar.gz
"

mkdir -p downloads
for file in $archives SHA256SUMS; do
  curl -fL --output "downloads/$file" "$release$file"
done
(cd downloads && sha256sum -c --ignore-missing SHA256SUMS)

rm -rf dist
for archive in $archives; do
  platform="${archive%.tar.gz}"
  platform="${platform##*.}"
  folder="dist/$platform/words"
  mkdir -p "$folder/ruby"
  tar -xzf "downloads/$archive" -C "$folder/ruby" --strip-components=1
  cp -R words.rb bundle "$folder/"
  case "$platform" in
    *windows*)
      cp words.cmd "$folder/"
      (cd "dist/$platform" && zip -qr "../words-$platform.zip" words)
      ;;
    *)
      cp words "$folder/"
      # Without these, a Mac adds files and attributes that only a Mac reads.
      COPYFILE_DISABLE=1 tar --no-xattrs -czf "dist/words-$platform.tar.gz" -C "dist/$platform" words
      ;;
  esac
done
```
<!-- SPDX-SnippetEnd -->

Then run it:

```sh
sh package.sh
```

It leaves these files in `dist`, beside a folder for each:

```text
words-arm64_linux.tar.gz
words-macos.tar.gz
words-x86_64_linux.tar.gz
words-x86_64_windows.zip
```

## Try each package where it will run

Unpack each package on a computer of its system, ideally one where Ruby was never installed, and run the launcher from a folder other than the program's. That finds a gem you forgot, and a file your program looks for in the current folder instead of its own (`__dir__`).

## Sign the program for macOS

The files in a macOS ruby have ad hoc signatures, which name no developer. If a person downloads your package with a browser, macOS won't open the programs in it until you have signed them with your Developer ID and had Apple notarize them. Apple's [Signing Mac Software with Developer ID](https://developer.apple.com/developer-id/) explains both. Sign `ruby/bin/ruby` and each `.dylib` and `.bundle` file under `ruby/lib`, after you install the gems.

## Read the licenses

When you give someone the package, you distribute the ruby in it, under the licenses of its parts. Read `ruby/notices/NOTICES.txt` in each package, and see [Licenses in a ruby](../explanation/licenses-in-a-ruby.md).
