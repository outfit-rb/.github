# How to run your code on Ruby's master

In this guide you run your program's or gem's tests on a ruby built from Ruby's master, the next version of Ruby, before Ruby's maintainers release it. Each day, Outfit's build compiles rubies of Ruby's master from that day's snapshot of it, and Outfit's release automation publishes them in [outfit-rb/builds-dev](https://github.com/outfit-rb/builds-dev), with the default ruby and the opt-in ruby for every platform.

## Download the newest ruby of Ruby's master

<details open>
<summary><strong>macOS (Apple silicon)</strong></summary>

```console
% curl -LO https://github.com/outfit-rb/builds-dev/releases/latest/download/ruby-4.1.0-dev.macos.tar.gz
% tar -xzf ruby-4.1.0-dev.macos.tar.gz
% ruby-macos/bin/ruby -v
ruby 4.1.0dev (2026-12-10 master 6fa0a47c5b) +PRISM [arm64-darwin25]
```

</details>

<details>
<summary><strong>Windows (x64), in PowerShell</strong></summary>

```console
PS> curl.exe -LO https://github.com/outfit-rb/builds-dev/releases/latest/download/ruby-4.1.0-dev.x86_64_windows.tar.gz
PS> tar -xzf ruby-4.1.0-dev.x86_64_windows.tar.gz
PS> .\ruby-x86_64_windows\bin\ruby -v
ruby 4.1.0dev (2026-12-10 master 6fa0a47c5b) +PRISM [x64-mingw-ucrt]
```

</details>

<details>
<summary><strong>Linux (x64)</strong></summary>

```console
$ curl -LO https://github.com/outfit-rb/builds-dev/releases/latest/download/ruby-4.1.0-dev.x86_64_linux.tar.gz
$ tar -xzf ruby-4.1.0-dev.x86_64_linux.tar.gz
$ ruby-x86_64_linux/bin/ruby -v
ruby 4.1.0dev (2026-12-10 master 6fa0a47c5b) +PRISM [x86_64-linux]
```

</details>

The revision after `master` is the commit of Ruby's master that the ruby was built from.

## Run your tests with it

Run your tests with the ruby's `bin/ruby` and `bin/bundle`, as you would with any ruby, and compare the results with a run on a release of Ruby. When they differ, the change is in Ruby's master, in your code, or in a gem you use; run a newer day's ruby to see whether it lasts.

## What a ruby of Ruby's master holds

A file's name has the version of Ruby that master has, such as `4.1.0-dev`. Otherwise the files, and what each archive contains, are those of a release of Outfit's rubies: [What a release holds](../reference/releases.md) lists them.
