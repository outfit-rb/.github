# How to install a ruby with mise

This guide shows you how to make one of Outfit's rubies the Ruby of a project, or of your computer, with [mise](https://mise.jdx.dev). mise downloads the ruby for your platform from the releases of [outfit-rb/builds](https://github.com/outfit-rb/builds), on macOS, Linux, and Windows.

You need mise [installed and activated](https://mise.jdx.dev/getting-started.html), and a computer that [a ruby exists for](../reference/releases.md#platforms).

> [!WARNING]
> On a Mac with an Intel processor, mise installs the ruby for Apple silicon, which can't run there. Outfit has no ruby for those Macs.

## Install the newest ruby

1. In your project's `mise.toml`, add:

   <!-- SPDX-SnippetBegin
   SPDX-SnippetCopyrightText: 2026 setdef
   SPDX-License-Identifier: MIT-0 -->
   ```toml
   [tools."github:outfit-rb/builds"]
   version = "latest"
   minimum_release_age = "0s"
   matching_regex = '(macos|linux|musl|windows)\.tar\.gz$'
   ```
   <!-- SPDX-SnippetEnd -->

   The regular expression leaves out the release's other files, such as the opt-in rubies and the sources. mise picks the ruby for each person's computer from the rest, so the same lines work for everyone on the project.

   With `minimum_release_age` at `0s`, mise installs a release as soon as it is out. You give up the day that mise otherwise waits, in which a bad release could be found before it reaches you. To keep the wait, leave that line out.

   For every project on your computer, put the lines in `~/.config/mise/config.toml` instead.

2. Install it, and check which Ruby you get:

   <details>
   <summary>macOS</summary>

   ```console
   % mise install
   % ruby -v
   ruby 4.1.0 (2026-12-25 revision 149c31e378) +PRISM [arm64-darwin25]
   ```

   </details>

   <details>
   <summary>Linux</summary>

   ```console
   $ mise install
   $ ruby -v
   ruby 4.1.0 (2026-12-25 revision 149c31e378) +PRISM [x86_64-linux]
   ```

   </details>

   <details>
   <summary>Windows</summary>

   ```console
   > mise install
   > ruby -v
   ruby 4.1.0 (2026-12-25 revision 149c31e378) +PRISM [x64-mingw-ucrt]
   ```

   </details>

If `ruby -v` prints another Ruby, look for a `ruby` tool in your `mise.toml` or `~/.config/mise/config.toml`, and remove it.

mise checks each download against the checksum GitHub lists for it, and checks [GitHub's attestation](../reference/releases.md#attestations) that the file is in a release of outfit-rb/builds.

## Keep everyone on the same ruby

`latest` is the newest release when a computer installs it, so computers that install on different days can have different releases. To have every computer install the same release until you decide otherwise, make a lockfile, and commit it:

```sh
touch mise.lock
mise lock
```

`mise.lock` then has the URL and SHA-256 of the ruby for each platform. To move to a newer release, run `mise upgrade`.

Each release of outfit-rb/builds that mise installs is a ruby in a new folder, without the gems you installed into the last one. Install a project's gems from its `Gemfile`, with `bundle install`, after each move.

## Use mise's `ruby` tool instead

mise's built-in `ruby` tool installs rubies from [jdx/ruby](https://github.com/jdx/ruby), and can install Outfit's. Use it when something else reads the `ruby` line of your `mise.toml`, or when your project chooses its Ruby with a `.ruby-version` file. It installs Outfit's rubies on macOS and glibc Linux only, and you write the release into the URL:

<!-- SPDX-SnippetBegin
SPDX-SnippetCopyrightText: 2026 setdef
SPDX-License-Identifier: MIT-0 -->
```toml
[tools]
ruby = "4.1.0"

[settings.ruby]
compile = false
precompiled_url = "https://github.com/outfit-rb/builds/releases/download/v0.5.4/ruby-{version}.{platform}.tar.gz"
```
<!-- SPDX-SnippetEnd -->

Give `precompiled_url` a whole URL, as here. With only a repository, `outfit-rb/builds`, mise looks for a release tagged with Ruby's version and fails with `no precompiled ruby found`, because Outfit numbers its releases separately from Ruby's.

mise doesn't check a ruby it downloads this way against GitHub's checksum or attestation.

## Install an opt-in ruby

[An opt-in ruby](../reference/rubies.md#opt-in-rubies) has GMP, a library for arithmetic on large Integers, and on glibc Linux libxcrypt, for more hash formats in [`String#crypt`](../reference/rubies.md#stringcrypt). On ARM64 Linux, the opt-in ruby also runs with [an older glibc](../reference/releases.md#platforms) than the default one. The licenses of the code it adds [require more of you](../explanation/licenses-in-a-ruby.md#two-rubies-for-each-platform) if you distribute the ruby. To install it, ask for it in the regular expression:

<!-- SPDX-SnippetBegin
SPDX-SnippetCopyrightText: 2026 setdef
SPDX-License-Identifier: MIT-0 -->
```toml
[tools."github:outfit-rb/builds"]
version = "latest"
minimum_release_age = "0s"
matching_regex = '(macos|linux|musl|windows)_optin\.tar\.gz$'
```
<!-- SPDX-SnippetEnd -->

Run `mise install --force` when you change the regular expression of a release you already installed, since mise otherwise sees that release and does nothing.
