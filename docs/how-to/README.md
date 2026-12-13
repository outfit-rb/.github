# How-to guides

Each guide starts from a situation in your project and takes you to a result. Before you follow the guides for giving a program its ruby, work through [the tutorial](../tutorials/give-a-program-a-ruby.md).

## Giving a program its ruby

- [How to ship a Ruby program for several platforms](ship-a-program.md): a folder per platform, each with the program, a ruby, and the program's gems, and a script that starts it.
- [How to install a gem that has a native extension](install-a-native-gem.md): precompiled or compiled, what compiling an extension in C, C++, or Rust needs on each system, and what a compiled extension needs where you ship it.
- [How to make a C++ gem run on other Windows computers](ship-cpp-gems-to-windows.md): link GCC's C++ runtime into each C++ gem's extension, so that the program runs on x64 Windows computers without MSYS2.
- [How to keep a ruby's notices when you ship it](keep-the-notices.md): ship a ruby's `notices` folder with it, and find the licenses to comply with.

## Installing a ruby

- [How to install Outfit's rubies with mise](install-with-mise.md): install the opt-in ruby, or the default ruby, from Outfit's releases with mise, for a project; on Windows, install one with PowerShell instead.
- [How to pin and check a ruby](pin-and-check-a-ruby.md): download the same bytes every time, and refuse anything else.

## Embedding a ruby in an app

- [How to embed a ruby in an iOS app](embed-in-an-ios-app.md): add the XCFramework, give each extension a framework, and start CRuby.
- [How to embed a ruby in an Android app](embed-in-an-android-app.md): add the AAR, link the ruby's files to the extracted libraries, and start CRuby.

## Building Ruby yourself

- [How to apply a platform's patches to Ruby's source](apply-a-series.md): a platform's series, for Ruby's source and for OpenSSL's, what to do when a patch doesn't apply, and applying them from a build tool written in Ruby.

## Trying the next Ruby

- [How to run your code on Ruby's master](run-on-rubys-master.md): download a day's ruby of Ruby's master, and run your tests with it.
