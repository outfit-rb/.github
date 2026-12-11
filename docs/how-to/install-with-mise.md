# How to install Outfit's rubies with mise

In this guide you install Ruby from Outfit's releases with [mise](https://mise.jdx.dev), on macOS and Linux, instead of compiling it or using another project's build.

On Windows, mise installs [RubyInstaller](https://github.com/oneclick/rubyinstaller2)'s builds of Ruby, and doesn't take Outfit's. To use an Outfit ruby on Windows, download it from a release, as you do in [the tutorial](../tutorials/give-a-program-a-ruby.md).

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
precompiled_url = "https://github.com/outfit-rb/builds/releases/download/v1.3.0/ruby-{version}.{platform}_optin.tar.gz"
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
precompiled_url = "https://github.com/outfit-rb/builds/releases/download/v1.3.0/ruby-{version}.{platform}.tar.gz"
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
