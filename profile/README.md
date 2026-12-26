# What is Outfit?

Rubies for computers and phones of every kind, built from [Ruby](https://www.ruby-lang.org/)'s source, for anyone to take into their software.

https://github.com/user-attachments/assets/2eda2a54-8dcf-45a5-bd06-2d65c17f89d4

Someone who gives a Ruby program to a person without a ruby has to give them a ruby too. Outfit's build compiles CRuby for macOS, Linux, Windows, iOS, and Android, into a folder you can put anywhere and run from there, from Ruby's newest release and from each day's Ruby master. Each ruby comes with its notices and a software bill of materials, and you owe nothing for Outfit's part of it.

## How Outfit compares

- **A ruby you download, not one you compile.** With [ruby-build](https://github.com/rbenv/ruby-build), which rbenv uses, each computer compiles Ruby from source against that computer's libraries. With Outfit, you download a ruby built and checked for your platform, and it runs from whatever folder you put it in.
- **More platforms, mobile included.** [jdx/ruby](https://github.com/jdx/ruby) and [rv-ruby](https://github.com/spinel-coop/rv-ruby) have rubies for macOS and Linux. With Outfit, you also get rubies for Windows, iOS, and Android.
- **Native gems, compiled for your ruby.** With [Traveling Ruby](https://github.com/trubygems/traveling-ruby), your program gets only the native gems that its maintainers prebuilt. With Outfit, a ruby has Ruby's headers, so RubyGems can compile other native gems for it on macOS, Linux, and Windows, and you can compile them for an iOS or Android app.
- **Tomorrow's Ruby, today.** Traveling Ruby's rubies are of released versions of Ruby. With [Outfit's rubies of Ruby's master](https://github.com/outfit-rb/.github/blob/trunk/docs/how-to/run-on-rubys-master.md), you can run your program on the next Ruby every day before its release.
- **Pack it your way.** [tebako](https://github.com/tamatebako/tebako) packs your program into one executable. With Outfit, your program's ruby is a folder you can put in a zip, an installer, a Mac app, or a phone app.
- **Know what you ship.** Every ruby comes with its notices and an SPDX software bill of materials, and every change in Outfit's [patches to Ruby's source](https://github.com/outfit-rb/.github/blob/trunk/docs/explanation/changes-to-rubys-source.md) are transparent.
- **Phone apps, too.** Outfit's default ruby includes only code licensed to allow redistribution on any store, the App Store included. Want more? The [opt-in ruby](https://github.com/outfit-rb/.github/blob/trunk/docs/explanation/licenses-in-a-ruby.md) adds GMP, for faster arithmetic on large Integers, and, on glibc Linux, libxcrypt, for more `String#crypt` hash formats. Their licenses ask more of you.

## Where to start

[Outfit's documentation](https://github.com/outfit-rb/.github/blob/trunk/docs/README.md) has a place to start for each kind of reader: the tutorial [Put a ruby in a Ruby program's folder](https://github.com/outfit-rb/.github/blob/trunk/docs/tutorials/give-a-program-a-ruby.md), and guides for mise, apps on phones, tools that download rubies, building Ruby yourself, and trying the next Ruby.

## The projects

- [outfit-rb/builds](https://github.com/outfit-rb/builds): a ruby for every platform, from Ruby's newest release.
- [outfit-rb/builds-dev](https://github.com/outfit-rb/builds-dev): a ruby of each day's Ruby master, for every platform where that day's ruby builds and passes Outfit's checks.
- [outfit-rb/build-tools](https://github.com/outfit-rb/build-tools): the code that builds, checks, and audits a ruby, and the reusable workflows that build every platform's.
- [outfit-rb/patches](https://github.com/outfit-rb/patches): Outfit's changes to the source of Ruby and of OpenSSL, each with its reason and sources.

## Getting help

Ask on the [Outfit forum](https://forum.setdef.com/c/outfit/20), for questions and problems alike.

To send a patch to any of these projects, email it with `git send-email` to `replies+outfit@forum.setdef.com`. [git-send-email.io](https://git-send-email.io) shows how to set that up, and [Send a patch](https://github.com/setdef/discourse-git-patches/blob/trunk/docs/send-patches.md) covers the rest, such as a new version of your patch or a series.

Report a security vulnerability privately, as the `SECURITY.md` of the project it's in says.
