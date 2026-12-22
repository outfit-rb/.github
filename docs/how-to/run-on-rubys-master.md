# How to run a program on Ruby's master

This guide shows you how to run your program or its tests on the Ruby that its maintainers are working on, before they release it. Each day, [outfit-rb/builds-dev](https://github.com/outfit-rb/builds-dev) releases rubies built from the newest commit of Ruby's master, so a change in Ruby that breaks your program reaches you the day after it lands.

> [!WARNING]
> These rubies are for testing. Any day's Ruby may crash or behave differently from the day before, so don't give one to the people who use your program.

## On your computer

If you use [mise](https://mise.jdx.dev), put this in a `mise.toml`:

<!-- SPDX-SnippetBegin
SPDX-SnippetCopyrightText: 2026 setdef
SPDX-License-Identifier: MIT-0 -->
```toml
[tools."github:outfit-rb/builds-dev"]
version = "latest"
minimum_release_age = "0s"
matching_regex = '(macos|linux|musl|windows)\.tar\.gz$'
```
<!-- SPDX-SnippetEnd -->

Without `minimum_release_age`, mise would wait a day before it installs a release.

Install the ruby, and look at the day and the commit of Ruby's master it is from:

```console
% mise install
% mise exec -- ruby -v
ruby 4.1.0dev (2026-12-21 master 7bc5bc38c7) +PRISM [arm64-darwin25]
```

Then install your gems, and run your tests as you otherwise do, after `mise exec --`:

```sh
mise exec -- bundle install
mise exec -- bundle exec rake test
```

To move to the next day's ruby, run `mise upgrade`, and then `bundle install` again, since each ruby is a new folder without your gems.

Without mise, download a file and unpack it as in [Put a ruby in a Ruby program's folder](../tutorials/give-a-program-a-ruby.md#put-a-ruby-beside-it). The files have the same names, with `dev` for the version:

```text
https://github.com/outfit-rb/builds-dev/releases/download/v0.2.23/ruby-4.1.0-dev.x86_64_linux.tar.gz
```

## Each day, in CI

Run the same commands in your CI, on a schedule. Keep them in a job of their own that may fail without failing the rest, since a day's Ruby can break your tests through no fault of yours. mise's guide to [continuous integration](https://mise.jdx.dev/continuous-integration.html) shows how to install mise there.

## When something breaks

First, check whether a gem or Ruby changed. Run the tests again with [the newest ruby of a release](install-with-mise.md) and the same `Gemfile.lock`.

**If a gem won't install** because no version of it allows the next Ruby, its maintainers have set an upper bound on Ruby's version, often in its precompiled gems only. [How to install a gem with a native extension](install-a-native-gem.md#find-out-whether-rubygems-has-to-compile-it) covers that case.

**If Ruby changed,** find the day it did. Every day's ruby stays in [the releases](https://github.com/outfit-rb/builds-dev/releases), and each release's notes link to its commit of Ruby. Give `version` the number of an older release, such as `"0.2.20"`, and run `mise install`. Halve the distance until you have two neighboring days, one that works and one that doesn't. Then read the commits between them on GitHub:

```text
https://github.com/ruby/ruby/compare/OLDER_COMMIT...NEWER_COMMIT
```

Search [Ruby's issue tracker](https://bugs.ruby-lang.org) for the change before you report it. The rubies are built with [Outfit's patches](../reference/patches.md), so if a file that a patch changes is involved, ask on [Outfit's forum](https://forum.setdef.com/c/outfit/20) first.

## When your platform's ruby is missing

If Ruby's master doesn't build or pass Ruby's specs on a platform one day, that day's release leaves the platform's rubies out, and [an issue](https://github.com/outfit-rb/builds-dev/issues) says what failed. mise then can't find a file for your platform. Install the release before it until a later one has your platform again.
