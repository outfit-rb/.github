# How to compile a gem for an iOS app

This guide shows you how to compile a gem's C extension for iOS, and use the gem in an app that you [embedded Ruby in](embed-in-an-ios-app.md). Bundler compiles your gems on your Mac, with Xcode's compiler and the headers of the ruby in the app, once for devices and once for the Simulator. The example is [bcrypt](https://rubygems.org/gems/bcrypt).

You need the project from that guide, with its build phase, and a macOS ruby of the same version as the ruby in the app. [Install one with mise](install-with-mise.md).

## Describe the compiler

Each slice of `OutfittedRuby.xcframework` has an `rbconfig.rb`, which says how to compile an extension for it. The path of the compiler there is the one on the computer that built the ruby. Save this beside your `.xcodeproj` as `ios_rbconfig.rb`, to put your Mac's in its place:

<!-- SPDX-SnippetBegin
SPDX-SnippetCopyrightText: 2026 setdef
SPDX-License-Identifier: MIT-0 -->
```ruby
# The configuration of the ruby for the slice in SLICE, with this Mac's Xcode.
slice = File.join(__dir__, "OutfittedRuby.xcframework", ENV.fetch("SLICE"))
load Dir.glob("#{slice}/lib/ruby/*/*/rbconfig.rb").first, Module.nesting.first

sdk = slice.end_with?("simulator") ? "iphonesimulator" : "iphoneos"
[RbConfig::CONFIG, RbConfig::MAKEFILE_CONFIG].each do |config|
  %w[CC CXX].each { |key| config[key] = "xcrun --sdk #{sdk} #{config[key][/clang\S* -target \S+/]}" }
  config["LIBRUBYARG"] = "-F#{slice} -framework OutfittedRuby"
end
```
<!-- SPDX-SnippetEnd -->

Bundler loads this file in a module, and `Module.nesting.first` loads the ruby's file into the same one, so the Ruby that runs Bundler keeps its configuration.

## Compile the gems

1. List your gems in `program/Gemfile`:

   <!-- SPDX-SnippetBegin
   SPDX-SnippetCopyrightText: 2026 setdef
   SPDX-License-Identifier: MIT-0 -->
   ```ruby
   source "https://rubygems.org"

   gem "bcrypt"
   ```
   <!-- SPDX-SnippetEnd -->

2. Compile them for each slice, in the folder of your `.xcodeproj`:

   <!-- SPDX-SnippetBegin
   SPDX-SnippetCopyrightText: 2026 setdef
   SPDX-License-Identifier: MIT-0 -->
   ```sh
   rm -rf gems
   for slice in ios-arm64 ios-arm64-simulator; do
     (cd program && SLICE=$slice BUNDLE_PATH=../gems/$slice BUNDLE_FORCE_RUBY_PLATFORM=true \
       bundle install --standalone --target-rbconfig="$PWD/../ios_rbconfig.rb")
   done
   ```
   <!-- SPDX-SnippetEnd -->

   With `BUNDLE_FORCE_RUBY_PLATFORM`, Bundler takes every gem's source. RubyGems has one name, `arm64-darwin`, for a Mac and an iPhone, so without it Bundler can take a gem that was published compiled for a Mac.

Do the second step again whenever you change `Gemfile`, or the ruby in the app. It starts without the folder `gems`, because Bundler doesn't compile a gem again that is already there.

## Use a gem in the app

Load the gems at the top of `program/main.rb`, and then use one:

<!-- SPDX-SnippetBegin
SPDX-SnippetCopyrightText: 2026 setdef
SPDX-License-Identifier: MIT-0 -->
```ruby
require_relative "bundle/bundler/setup"
require "bcrypt"

password = BCrypt::Password.create("correct horse battery staple")
puts password.version, password == "correct horse battery staple"
```
<!-- SPDX-SnippetEnd -->

Run the app. Xcode's console shows `2a`, the version of the hash, and `true`.

The [build phase](embed-in-an-ios-app.md#add-the-build-phase) copied the gems for the slice into the app, as `program/bundle`, and made a framework of the extension, `gem.bcrypt-ext.bundle.framework`. If Ruby says `cannot load such file -- bundle/bundler/setup`, your build phase doesn't copy the folder `gems`. Take the script from that page again.

## Compile a gem that needs a library

An extension can use the libraries in iOS, such as SQLite. The gem [sqlite3](https://rubygems.org/gems/sqlite3) compiles a copy of SQLite instead, for your Mac, and its extension then doesn't compile for iOS. The gem has an option to use the system's. Set it before you compile the gems:

<!-- SPDX-SnippetBegin
SPDX-SnippetCopyrightText: 2026 setdef
SPDX-License-Identifier: MIT-0 -->
```sh
export BUNDLE_BUILD__SQLITE3=--enable-system-libraries
```
<!-- SPDX-SnippetEnd -->

Bundler gives the options in `BUNDLE_BUILD__` and a gem's name to that gem's `extconf.rb`. A library that iOS doesn't have is yours to compile, for each slice.

## Gems this can't compile

Bundler compiles an extension for another platform only when an `extconf.rb` builds it, from C or C++.

> [!WARNING]
> When a gem builds its extension with a Rakefile, as digest-crc does, Bundler prints `--target-rbconfig is not yet supported for Rake extensions. Ignoring`, compiles the extension for your Mac, and says `Bundle complete!`. The app can't load it. Look for that line in what Bundler prints.

A gem written in Rust doesn't compile this way.

Before you distribute the app, read [What is yours to look after](../explanation/licenses-in-a-ruby.md#what-is-yours-to-look-after): the notices in the ruby don't cover your gems.
