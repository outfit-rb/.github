# How to install Outfit's rubies with mise

In this guide you install Ruby from Outfit's releases with [mise](https://mise.jdx.dev), on macOS and Linux, instead of compiling it or using another project's build.

On Windows, mise's `ruby` installs [RubyInstaller](https://github.com/oneclick/rubyinstaller2)'s builds of Ruby, not Outfit's. [On Windows, without mise](#on-windows-without-mise) installs an Outfit ruby there with PowerShell.

## Pin a release

Each release of Outfit has rubies of one version of Ruby, and every release stays on GitHub with all its files. So name a release by its tag in the URL, and the version of Ruby its rubies are built from; the [release's page](https://github.com/outfit-rb/builds/releases) lists its files. In the project's `mise.toml`:

<!-- SPDX-SnippetBegin -->
<!-- SPDX-License-Identifier: MIT-0 -->
<!-- SPDX-SnippetCopyrightText: 2026 setdef -->
```toml
[tools]
ruby = "4.1.0-preview2"

[settings.ruby]
compile = false
precompiled_url = "https://github.com/outfit-rb/builds/releases/download/v0.3.6/ruby-{version}.{platform}_optin.tar.gz"
```
<!-- SPDX-SnippetEnd -->

With `_optin` after `{platform}`, mise installs the opt-in ruby. A ruby you install with mise runs only on your computer, and nobody else receives it, so take the opt-in ruby unless you'll ship the default one; [About the two rubies and their licenses](../explanation/licenses-in-a-ruby.md) explains the difference.

Then install it, and check which Ruby mise runs for the project:

<details open>
<summary><strong>macOS (Apple silicon)</strong></summary>

```console
% mise install
% mise x -- ruby -v
ruby 4.1.0preview2 (2026-12-08 master 30054fe83a) +PRISM [arm64-darwin25]
```

</details>

<details>
<summary><strong>Linux (x64)</strong></summary>

```console
$ mise install
$ mise x -- ruby -v
ruby 4.1.0preview2 (2026-12-08 master 30054fe83a) +PRISM [x86_64-linux]
```

</details>

mise fills in `{version}` from `[tools]`, and `{platform}` with your computer's word, such as `macos` or `x86_64_linux`, the [words in Outfit's file names](../reference/releases.md#platforms). With `compile = false`, mise stops with an error rather than compile Ruby when the release has no such file.

To move to a newer Ruby, change the tag and the version together, to a newer release and the version of Ruby its rubies are built from. A pinned release never gets a fix, so move promptly when a newer release has one; [Keep the pin current](pin-and-check-a-ruby.md#keep-the-pin-current) says how to hear of one.

## Or take the default ruby

If you'll ship the default ruby, take it with mise too, so that you test your program or app with the ruby you ship: remove `_optin` from `precompiled_url`.

<!-- SPDX-SnippetBegin -->
<!-- SPDX-License-Identifier: MIT-0 -->
<!-- SPDX-SnippetCopyrightText: 2026 setdef -->
```toml
[settings.ruby]
compile = false
precompiled_url = "https://github.com/outfit-rb/builds/releases/download/v0.3.6/ruby-{version}.{platform}.tar.gz"
```
<!-- SPDX-SnippetEnd -->

## Or follow the newest release

To always take the newest release, put `latest` in place of `download/TAG`:

<!-- SPDX-SnippetBegin -->
<!-- SPDX-License-Identifier: MIT-0 -->
<!-- SPDX-SnippetCopyrightText: 2026 setdef -->
```toml
[settings.ruby]
compile = false
precompiled_url = "https://github.com/outfit-rb/builds/releases/latest/download/ruby-{version}.{platform}_optin.tar.gz"
```
<!-- SPDX-SnippetEnd -->

> [!WARNING]
> The newest release has rubies only of the newest release of Ruby. Once a release has rubies of a newer version, such as 4.1.1 after 4.1.0, or 4.2.0 after 4.1.5, the newest release no longer has a ruby of the version in your `[tools]`, and `mise install` fails on any computer that doesn't have it yet, until you change the version. Pin a release wherever that would break a build, such as in CI.

## On musl Linux

mise doesn't detect a musl system's word. Name its two parts in `[settings.ruby]`, so that `{platform}` is `x86_64_linux_musl` or `arm64_linux_musl`:

<!-- SPDX-SnippetBegin -->
<!-- SPDX-License-Identifier: MIT-0 -->
<!-- SPDX-SnippetCopyrightText: 2026 setdef -->
```toml
precompiled_arch = "x86_64"
precompiled_os = "linux_musl"
```
<!-- SPDX-SnippetEnd -->

## Check the download

mise doesn't check an attestation for a download from a URL template. To have it check each download, give each Ruby entry in `mise.lock` a `checksum`. [How to pin and check a ruby](pin-and-check-a-ruby.md) has where to find each file's SHA-256.

## On Windows, without mise

On an x64 Windows PC, download the ruby from a release, check it, unpack it, and put its `bin` folder on your `PATH`, in PowerShell. Name the release by its tag and the version of Ruby its rubies are built from, as in [Pin a release](#pin-a-release). Type `curl.exe`, not `curl`, which in Windows PowerShell is another command:

```console
PS> curl.exe -LO https://github.com/outfit-rb/builds/releases/download/v0.3.6/ruby-4.1.0-preview2.x86_64_windows_optin.tar.gz
```

Check the file against the SHA-256 that the [release's page](https://github.com/outfit-rb/builds/releases) shows beside it, putting the digits in place of `SHA256`:

```console
PS> (Get-FileHash ruby-4.1.0-preview2.x86_64_windows_optin.tar.gz).Hash -eq "SHA256"
True
```

When it prints `False`, don't unpack the file: it isn't the one the release published. [How to pin and check a ruby](pin-and-check-a-ruby.md#check-the-download) has more.

`tar` makes one folder, `ruby-x86_64_windows_optin`. Move it to where the ruby will stay, as `outfit-ruby` in your home folder; the ruby runs from any folder it is moved to:

```console
PS> tar -xzf ruby-4.1.0-preview2.x86_64_windows_optin.tar.gz
PS> Move-Item ruby-x86_64_windows_optin $HOME\outfit-ruby
```

Put the folder's `bin` at the front of your account's `PATH`:

```console
PS> [Environment]::SetEnvironmentVariable("Path", "$HOME\outfit-ruby\bin;" + [Environment]::GetEnvironmentVariable("Path", "User"), "User")
```

Each PowerShell window you open afterward has the change. In a new window, check which ruby runs:

```console
PS> ruby -v
ruby 4.1.0preview2 (2026-12-08 master 30054fe83a) +PRISM [x64-mingw-ucrt]
```

As with mise, take the opt-in ruby unless you'll ship the default one: for the default ruby, remove `_optin` from the file's name and from the folder `tar` makes. For a ruby of Ruby's master, take it from [outfit-rb/builds-dev](https://github.com/outfit-rb/builds-dev/releases) instead: [How to run your code on Ruby's master](run-on-rubys-master.md#download-a-ruby-of-rubys-master) has the tag and file name to use in the URL.

To move to a newer release, delete `$HOME\outfit-ruby` with `Remove-Item -Recurse`, and repeat the steps up to the move. `PATH` already has the folder.
