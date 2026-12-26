# All documentation

Outfit makes rubies you can put in your software: CRuby for macOS, Linux, Windows, iOS, and Android, in a folder that runs from anywhere. In these pages, **a ruby** is one of those folders, and **Ruby** is the language and the project that Outfit builds them from.

**New here?** Start with the tutorial, [Put a ruby in a Ruby program's folder](tutorials/give-a-program-a-ruby.md). In it, you make a program that runs on a computer with no Ruby.

## Get something done

Guides for a goal you already have:

- **Give a program to people without Ruby**
  - [Package a program for macOS, Linux, and Windows](how-to/package-a-program.md), from one computer.
  - [Install a gem with a native extension](how-to/install-a-native-gem.md) into a ruby.
- **Put Ruby in a phone app**
  - [Embed Ruby in an iOS app](how-to/embed-in-an-ios-app.md), and [compile a gem for it](how-to/compile-a-gem-for-ios.md).
  - [Embed Ruby in an Android app](how-to/embed-in-an-android-app.md), and [compile a gem for it](how-to/compile-a-gem-for-android.md).
- **Use a ruby on your computer**
  - [Install a ruby with mise](how-to/install-with-mise.md).
  - [Run a program on Ruby's master](how-to/run-on-rubys-master.md).
- **Build on Outfit's work**
  - [Download rubies from a tool](how-to/download-rubies-from-a-tool.md).
  - [Apply a series of patches](how-to/apply-a-series.md) to Ruby's source, and compile it yourself.

## Look something up

- [Releases](reference/releases.md): the platforms, and the names of the files, versions, and URLs.
- [Rubies](reference/rubies.md): what is in a ruby on each platform, and how it differs from a Ruby you compile, including its JITs, its CA certificates, and `String#crypt`.
- [What the rubies fail, skip, or lack](reference/ruby-spec.md): the examples of Ruby's specs that each platform's rubies may fail or skip, and why.
- [Patches](reference/patches.md): every change to Ruby's and OpenSSL's source, and the variables that a program that embeds Ruby can set.

## Understand it

- [Rubies that run from any folder](explanation/rubies-that-run-from-any-folder.md): what usually ties a Ruby to one place, and what a ruby still needs from a computer.
- [Licenses in a ruby](explanation/licenses-in-a-ruby.md): whose work you distribute with a ruby, and why each platform has two.
- [Changes to Ruby's source](explanation/changes-to-rubys-source.md): why Outfit patches Ruby, and how it decides what to change.

## Get help

Ask on the [Outfit forum](https://forum.setdef.com/c/outfit/20), about problems and mistakes in these pages alike. If you found a security vulnerability, report it privately, as the `SECURITY.md` of the project it is in says.
