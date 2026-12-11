# How to make a C++ gem run on other Windows computers

In this guide you make each gem with a C++ extension in a Windows program's folder run on any x64 Windows computer you give the program to, including one without [MSYS2](https://www.msys2.org/). You need the program's folder for `x86_64_windows`, made as in [How to ship a Ruby program for several platforms](ship-a-program.md), and MSYS2's [UCRT64 toolchain](https://www.msys2.org/docs/environments/), as in [How to install a gem that has a native extension](install-a-native-gem.md).

On ARM64 Windows, a C++ extension compiled with MSYS2's [CLANGARM64 toolchain](https://www.msys2.org/docs/environments/) needs [LLVM's C++ runtime](https://libcxx.llvm.org/), which the `arm64_windows` ruby includes, so you don't need this guide for such an extension.

## Find the gems that need GCC's C++ runtime

A C++ extension compiled with MSYS2's GCC needs [GCC's C++ runtime](https://gcc.gnu.org/onlinedocs/libstdc++/), unless the runtime was linked into it. When Windows loads such an extension, it looks for the runtime's files, such as `libstdc++-6.dll`, on that computer, and a computer without [MSYS2](https://www.msys2.org/) doesn't have them. Outfit's x64 Windows rubies don't include them either.

In the program's folder, in PowerShell, list the files each extension needs with [`objdump`](https://sourceware.org/binutils/docs/binutils/objdump.html), with the UCRT64 toolchain's `bin` first on `PATH`:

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

It prints the path of each extension that needs one of those files, and the files it needs. The gem's name is the folder after `gems\` in that path, without its version: `re2` for `gems\re2-2.29.0`. If it prints nothing, no extension in the folder needs GCC's C++ runtime, and you're done.

## Link the runtime into a gem that Bundler compiles

For each of those gems, tell [Bundler](https://bundler.io/) to compile its extension with GCC's runtime linked in, with a [build option](https://guides.rubygems.org/command-reference/bundle-config/), then compile the gem again with [`bundle pristine`](https://guides.rubygems.org/command-reference/bundle-pristine/). For the gem [`re2`](https://rubygems.org/gems/re2):

```console
PS> .\ruby-x86_64_windows\bin\bundle config set --local build.re2 --with-ldflags=-static
PS> .\ruby-x86_64_windows\bin\bundle pristine re2
```

`bundle config` saves the setting in the folder's `.bundle\config`, so Bundler uses it whenever it compiles the gem in this folder.

## Compile a gem that came precompiled

If `Gemfile.lock` lists the gem's version with `-x64-mingw-ucrt` at the end, such as `re2 (2.29.0-x64-mingw-ucrt)`, the gem came precompiled, and the setting doesn't apply to it, since [Bundler](https://bundler.io/) didn't compile it. In the `Gemfile`, mark the gem with [`force_ruby_platform`](https://guides.rubygems.org/gemfile/), so that Bundler installs its source instead:

<!-- SPDX-SnippetBegin -->
<!-- SPDX-License-Identifier: MIT-0 -->
<!-- SPDX-SnippetCopyrightText: 2026 setdef -->
```ruby
gem "re2", force_ruby_platform: true
```
<!-- SPDX-SnippetEnd -->

Then install it, and Bundler compiles it with the setting from [Link the runtime into a gem that Bundler compiles](#link-the-runtime-into-a-gem-that-bundler-compiles):

```console
PS> .\ruby-x86_64_windows\bin\bundle install
```

Compiling a gem from source can take many minutes, more for a gem that includes a large C++ library, as `re2` does.

## Check that the program runs without MSYS2

List the extensions' files again, as in [Find the gems that need GCC's C++ runtime](#find-the-gems-that-need-gccs-c-runtime). This time it prints nothing.

Then open a new PowerShell window, so that the change to `PATH` lasts only there, and run the program with only `C:\Windows\System32` and `C:\Windows` on `PATH`, as on a computer without [MSYS2](https://www.msys2.org/):

```console
PS> $env:PATH = "C:\Windows\System32;C:\Windows"
PS> .\start.cmd
```

Use the parts of the program that load its C++ gems. If they work, those gems' extensions load without MSYS2.

## When a gem won't compile from source

Some gems are published only precompiled, or don't compile with the UCRT64 toolchain. For such a gem, the computer that runs the program needs the runtime files the gem needs, such as `libstdc++-6.dll`, beside the ruby's `bin\ruby.exe`, where [Windows looks for a program's libraries](https://learn.microsoft.com/en-us/windows/win32/dlls/dynamic-link-library-search-order). You can put them there in one of two ways:

- **In the program's folder:** copy them from [MSYS2](https://www.msys2.org/)'s `ucrt64\bin` into `ruby-x86_64_windows\bin`.
- **From your installer:** if you ship the program with an installer, have it download them on the computer it installs the program on, from [MSYS2's package repository](https://repo.msys2.org/mingw/ucrt64/). `libstdc++-6.dll`, `libgcc_s_seh-1.dll`, and `libwinpthread-1.dll` are in the `ucrt64\bin` folders of the packages `mingw-w64-ucrt-x86_64-libstdc++`, `mingw-w64-ucrt-x86_64-libgcc`, and `mingw-w64-ucrt-x86_64-libwinpthread`. Have the installer check each package against the SHA-256 you recorded for it, as in [How to pin and check a ruby](pin-and-check-a-ruby.md). MSYS2 doesn't keep every older build of a package in its repository, so it can remove a package your installer pins: before you release an installer, check that each package it downloads is still there.

Either way, Outfit's notices don't cover those files' licenses: read them, and comply with them.
