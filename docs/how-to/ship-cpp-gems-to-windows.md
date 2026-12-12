# How to make a C++ gem run on other Windows computers

In this guide you make each gem with a C++ extension in a Windows program's folder run on any x64 Windows computer you give the program to, including one without [MSYS2](https://www.msys2.org/). You need the program's folder for `x86_64_windows`, made as in [How to ship a Ruby program for several platforms](ship-a-program.md), and MSYS2's [UCRT64 toolchain](https://www.msys2.org/docs/environments/), as in [How to install a gem that has a native extension](install-a-native-gem.md).

On ARM64 Windows, a C++ extension compiled with MSYS2's [CLANGARM64 toolchain](https://www.msys2.org/docs/environments/) needs [LLVM's C++ runtime](https://libcxx.llvm.org/), which the `arm64_windows` ruby includes, so you don't need this guide for such an extension.

## Find the gems that need GCC's C++ runtime

An extension compiled with MSYS2's GCC needs [GCC's C++ runtime](https://gcc.gnu.org/onlinedocs/libstdc++/), such as `libstdc++-6.dll`, unless the runtime is linked into it; a computer without MSYS2 doesn't have those files, and Outfit's x64 Windows rubies don't include them, so such an extension loads only where the computer or the program supplies them. A precompiled gem built without the runtime linked in, such as `re2` 2.29.0's, needs them, and so does an extension that RubyGems compiles with its default linking. [About native gems and platforms](../explanation/native-gems-and-platforms.md#why-c-and-rust-extensions-need-more) explains why.

In the program's folder, in PowerShell, with the UCRT64 toolchain's `bin` first on `PATH`, list each extension that needs one of those files, with [`objdump`](https://sourceware.org/binutils/docs/binutils/objdump.html):

<!-- SPDX-SnippetBegin -->
<!-- SPDX-License-Identifier: MIT-0 -->
<!-- SPDX-SnippetCopyrightText: 2026 setdef -->
```powershell
Get-ChildItem vendor\bundle -Recurse -Filter *.so | ForEach-Object {
  $needs = objdump -p $_.FullName | Select-String "DLL Name: (libstdc\+\+|libgcc_s|libwinpthread)"
  if ($needs) { $_.FullName; $needs }
}
```
<!-- SPDX-SnippetEnd -->

It prints the path of each such extension, and the files it needs. The gem's name is the folder after `gems\` in that path, without its version: `re2` for `gems\re2-2.29.0`. If it prints nothing, you're done.

## Add a build option for each gem that needs the runtime

In the folder's `.bundle\config`, add a line for each of those gems, with the gem's name in capitals and each hyphen in it as three underscores. For the gem [`re2`](https://rubygems.org/gems/re2):

```yaml
BUNDLE_BUILD__RE2: "--with-ldflags=\"-static-libgcc -Wl,-Bstatic -lstdc++ -lwinpthread -Wl,-Bdynamic\""
```

When [Bundler](https://bundler.io/) compiles the gem, it passes this [build option](https://guides.rubygems.org/command-reference/bundle-config/) to the gem's build, so that GCC's C++ runtime is linked into the extension. Keep the quotes around the flags as shown.

> [!WARNING]
> Don't shorten the option to `--with-ldflags=-static`: with it, the gem's build stops at its check for the C++ runtime.

## Mark each precompiled gem to be compiled

If `Gemfile.lock` lists one of those gems with `-x64-mingw-ucrt` at the end of its version, such as `re2 (2.29.0-x64-mingw-ucrt)`, the gem came precompiled, and Bundler won't apply the build option to it. In the `Gemfile`, add [`force_ruby_platform`](https://guides.rubygems.org/gemfile/) to that gem, so that Bundler installs and compiles its source instead:

<!-- SPDX-SnippetBegin -->
<!-- SPDX-License-Identifier: MIT-0 -->
<!-- SPDX-SnippetCopyrightText: 2026 setdef -->
```ruby
gem "re2", force_ruby_platform: true
```
<!-- SPDX-SnippetEnd -->

## Install the gems again

Remove the folder's `vendor\bundle`, and install the gems again, so that Bundler compiles those gems with their build options:

```console
PS> Remove-Item -Recurse vendor\bundle
PS> .\ruby-x86_64_windows\bin\bundle install
```

Compiling a gem from source takes longer than installing a precompiled one, most of all for a gem that includes a large C++ library, as `re2` does.

## Check that the program runs without MSYS2

List the extensions again, as in [Find the gems that need GCC's C++ runtime](#find-the-gems-that-need-gccs-c-runtime). This time it prints nothing.

Then open a new PowerShell window, so that the change to `PATH` lasts only there, and run the program with only `C:\Windows\System32` and `C:\Windows` on `PATH`, as on a computer without MSYS2:

```console
PS> $env:PATH = "C:\Windows\System32;C:\Windows"
PS> .\start.cmd
```

Use the parts of the program that load its C++ gems. If they work, those gems' extensions load without MSYS2.

## When a gem won't compile from source

Some gems are published only precompiled, or don't compile with the UCRT64 toolchain. For such a gem, the computer that runs the program needs the runtime files the gem needs, such as `libstdc++-6.dll`, beside the ruby's `bin\ruby.exe`, where [Windows looks for a program's libraries](https://learn.microsoft.com/en-us/windows/win32/dlls/dynamic-link-library-search-order). Put them there in one of two ways:

- **In the program's folder:** copy them from [MSYS2](https://www.msys2.org/)'s `ucrt64\bin` into `ruby-x86_64_windows\bin`.
- **From your installer:** if you ship the program with an installer, have it download them on the computer it installs the program on, from [MSYS2's package repository](https://repo.msys2.org/mingw/ucrt64/). `libstdc++-6.dll`, `libgcc_s_seh-1.dll`, and `libwinpthread-1.dll` are in the `ucrt64\bin` folders of the packages `mingw-w64-ucrt-x86_64-libstdc++`, `mingw-w64-ucrt-x86_64-libgcc`, and `mingw-w64-ucrt-x86_64-libwinpthread`. Have the installer check each package against the SHA-256 you recorded for it, as in [How to pin and check a ruby](pin-and-check-a-ruby.md). MSYS2 doesn't keep every older build of a package in its repository, so before you release an installer, check that each package it downloads is still there.

Either way, Outfit's notices don't cover those files' licenses: read them, and comply with them.
