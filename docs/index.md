# Outfit

Give your Ruby program to people who don't have Ruby.

Outfit builds rubies for macOS, Linux, Windows, iOS, and Android: CRuby, built from Ruby's source, in a folder you can put anywhere and run from there. Put one beside your program, and the people you give it to run it without installing a ruby. Each ruby comes with its notices and a software bill of materials, and Outfit asks nothing of you for its part of it.

Outfit is for Ruby developers who want to hand a command-line tool, a desktop program, or an app on a phone to anyone, and for the tools that package Ruby programs for them.

## How Outfit compares

- **A ruby you download, not one you compile.** With [ruby-build](https://github.com/rbenv/ruby-build), which rbenv uses, each computer compiles Ruby from source against that computer's libraries. With Outfit, you download a ruby built and checked for your platform, and it runs from whatever folder you put it in.
- **Every platform, phones included.** [jdx/ruby](https://github.com/jdx/ruby) and [rv-ruby](https://github.com/spinel-coop/rv-ruby) publish rubies for macOS and Linux. With Outfit, you also get rubies for Windows, iOS, and Android.
- **Any gem, compiled for your ruby.** With [Traveling Ruby](https://github.com/trubygems/traveling-ruby), your program gets only the native gems it prebuilt. With Outfit, a ruby has the headers and libraries a gem's native extension compiles against, so any gem works.
- **Tomorrow's Ruby, today.** Traveling Ruby builds released versions of Ruby. With [Outfit's rubies of Ruby's master](how-to/run-on-rubys-master.md), you can run your program on the next Ruby every day before its release.
- **Pack it your way.** [tebako](https://github.com/tamatebako/tebako) packs your program into one executable. With Outfit, your program's ruby is a folder you can put in a zip, an installer, a Mac app, or a phone app.
- **Know what you ship.** Every ruby comes with its notices and an SPDX software bill of materials, and every change Outfit makes to Ruby's source is [public, with its reason](explanation/changes-to-rubys-source.md).

## A first example

Download a ruby, move it into a program's folder, and run its `ruby` there:

<details open>
<summary><strong>macOS (Apple silicon)</strong></summary>

```console
% curl -LO https://github.com/outfit-rb/builds/releases/latest/download/ruby-4.1.0-preview2.macos.tar.gz
% tar -xzf ruby-4.1.0-preview2.macos.tar.gz
% mkdir greeter
% mv ruby-macos greeter/ruby
% greeter/ruby/bin/ruby -ropenssl -e 'puts "Ruby #{RUBY_VERSION}, with #{OpenSSL::OPENSSL_LIBRARY_VERSION}"'
Ruby 4.1.0, with OpenSSL 3.5.10 1 Dec 2026
```

</details>

<details>
<summary><strong>Windows (x64), in PowerShell</strong></summary>

```console
PS> curl.exe -LO https://github.com/outfit-rb/builds/releases/latest/download/ruby-4.1.0-preview2.x86_64_windows.tar.gz
PS> tar -xzf ruby-4.1.0-preview2.x86_64_windows.tar.gz
PS> mkdir greeter
PS> Move-Item ruby-x86_64_windows greeter\ruby
PS> .\greeter\ruby\bin\ruby -ropenssl -e 'puts %(Ruby #{RUBY_VERSION}, with #{OpenSSL::OPENSSL_LIBRARY_VERSION})'
Ruby 4.1.0, with OpenSSL 3.5.10 1 Dec 2026
```

</details>

<details>
<summary><strong>Linux (x64)</strong></summary>

```console
$ curl -LO https://github.com/outfit-rb/builds/releases/latest/download/ruby-4.1.0-preview2.x86_64_linux.tar.gz
$ tar -xzf ruby-4.1.0-preview2.x86_64_linux.tar.gz
$ mkdir greeter
$ mv ruby-x86_64_linux greeter/ruby
$ greeter/ruby/bin/ruby -ropenssl -e 'puts "Ruby #{RUBY_VERSION}, with #{OpenSSL::OPENSSL_LIBRARY_VERSION}"'
Ruby 4.1.0, with OpenSSL 3.5.10 1 Dec 2026
```

</details>

After the move, `ruby` found CRuby's library and the `openssl` extension in the ruby's new folder. In the tutorial [Give a Ruby program a ruby of its own](tutorials/give-a-program-a-ruby.md), you go on from here: you install a gem into the ruby, write a program beside it, and move the whole folder again.

## Compatibility

| System | Rubies | Runs on |
| - | - | - |
| macOS | Apple silicon | macOS 26.0 and later |
| Linux | x86_64 and ARM64, for glibc and for musl | glibc 2.28 and later (2.39 and later for ARM64's default ruby), or musl |
| Windows | x64 and ARM64 | Windows |
| iOS | an XCFramework, for an app | iOS and iPadOS 15.0 and later, and the Simulator |
| Android | an AAR, for an app | `arm64-v8a` and `x86_64`, API level 26 and later |

Each release of Outfit has rubies of the newest release of Ruby. [What a release holds](reference/releases.md) lists each file's name and what each archive contains.

## Installation

Download the archive for your platform from [the newest release](https://github.com/outfit-rb/builds/releases/latest), and unpack it beside your program. A ruby is one folder: you don't install anything else, or set anything outside it.

To install a ruby with mise instead, follow [How to install Outfit's rubies with mise](how-to/install-with-mise.md).

## Usage

- **To give a program to people on several platforms,** make a folder for each platform, with the program, a ruby, the program's gems, and a script that starts it, as [How to ship a Ruby program for several platforms](how-to/ship-a-program.md) shows. Ship each ruby's `notices/` folder with it, as [How to keep a ruby's notices when you ship it](how-to/keep-the-notices.md) says.
- **To run Ruby code inside an app,** embed the iOS or Android ruby, as [How to embed a ruby in an iOS app](how-to/embed-in-an-ios-app.md) and [in an Android app](how-to/embed-in-an-android-app.md) show.
- **To pin a ruby in a build script or CI,** follow [How to pin and check a ruby](how-to/pin-and-check-a-ruby.md).
- **To build CRuby yourself with Outfit's changes to its source,** follow [How to apply a platform's patches to Ruby's source](how-to/apply-a-series.md).
- **To try your code on the next version of Ruby,** follow [How to run your code on Ruby's master](how-to/run-on-rubys-master.md).

## Documentation

[The documentation](README.md) starts each kind of reader in the right place, and holds:

- [Tutorials](tutorials/README.md): a lesson you follow in order.
- [How-to guides](how-to/README.md): steps from a situation in your project to a result.
- [Reference](reference/README.md): the facts about what Outfit publishes.
- [Explanation](explanation/README.md): why Outfit's rubies and patches work as they do.

## Getting help

Ask on the [Outfit forum](https://forum.setdef.com/c/outfit/20), for questions and problems alike. Report a security vulnerability privately, through GitHub's private vulnerability reporting on the repository it's in, as that repository's `SECURITY.md` says, never on the forum.

## Contributing

Outfit's code and pins are in four repositories: [outfit-rb/build-tools](https://github.com/outfit-rb/build-tools), which holds the code that builds the rubies; [outfit-rb/builds](https://github.com/outfit-rb/builds), which pins what the rubies of each release of Ruby are built from and publishes them; [outfit-rb/builds-dev](https://github.com/outfit-rb/builds-dev), which does the same for each day's Ruby master; and [outfit-rb/patches](https://github.com/outfit-rb/patches), which holds Outfit's changes to Ruby's source. Read a repository's `CONTRIBUTING.md` before you change anything there.

## License

A ruby contains CRuby and the libraries compiled into it or shipped beside it, under several licenses; the ruby's `notices/NOTICES.txt` contains each license's full text, and [About the licenses in a ruby](explanation/licenses-in-a-ruby.md) explains what they ask of you. Outfit's files in a ruby, and its patches to Ruby's source, are under MIT-0. The code that builds the rubies is under AGPL-3.0-or-later, and this documentation under CC-BY-SA-4.0, with its examples under MIT-0.

## How this was made

I use three words for how code and prose comes to exist. Code or prose I wrote, I typed by hand, with nothing generated. Code or prose I wrought, an AI agent generated while I iterated with it, and I reviewed every change before committing it, so I take responsibility for every diff. Code or prose I requested, an agent built with little or no review from me, in the style of a "dark factory."

Outfit's code, its patches, its tests, and this documentation, this page included, were requested: agents built them from my goals and decisions, with little review of the diffs. In place of review, the project's rules require that every ruby pass its license audit and all of ruby/spec before Outfit releases it, that every patch apply to the Ruby source it's for, and that every check pass before each push. [declare-ai.org](https://declare-ai.org/1.0.0/total.html).
