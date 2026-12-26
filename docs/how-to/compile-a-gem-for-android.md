# How to compile a gem for an Android app

This guide shows you how to compile a gem's C extension for Android, and use the gem in an app that you [embedded Ruby in](embed-in-an-android-app.md). Bundler compiles your gems on your computer, a Mac or a Linux PC, with the Android NDK's compiler and the headers of the ruby in the app, once for each ABI. The example is [bcrypt](https://rubygems.org/gems/bcrypt).

You need the project from that guide, and:

- a ruby for your computer of the same version as the ruby in the app. [Install one with mise](install-with-mise.md).
- the [Android NDK](https://developer.android.com/ndk/downloads), release 26 or later, whose folder is in `ANDROID_NDK_ROOT`. Android Studio's SDK Manager installs it as `ndk/VERSION` in the SDK's folder.
- `make`.

## Describe the compiler

The ruby has an `rbconfig.rb` for each ABI, which says how to compile an extension for it. The paths of the NDK's tools there are the ones on the computer that built the ruby. Save this in your project's folder as `android_rbconfig.rb`, to put your NDK's in their place:

<!-- SPDX-SnippetBegin
SPDX-SnippetCopyrightText: 2026 setdef
SPDX-License-Identifier: MIT-0 -->
```ruby
# The configuration of the ruby for the ABI in ABI, with this computer's NDK.
abi = ENV.fetch("ABI")
platform = { "arm64-v8a" => "aarch64-linux-android", "x86_64" => "x86_64-linux-android" }.fetch(abi)
load Dir.glob("#{__dir__}/ruby-android/lib/ruby/*/#{platform}/rbconfig.rb").first, Module.nesting.first

tools = Dir.glob("#{ENV.fetch("ANDROID_NDK_ROOT")}/toolchains/llvm/prebuilt/*/bin").first
[RbConfig::CONFIG, RbConfig::MAKEFILE_CONFIG].each do |config|
  %w[CC CXX AR RANLIB].each { |key| config[key] = File.join(tools, File.basename(config[key])) }
  config["LIBRUBYARG"] = "-L#{__dir__}/app/src/main/jniLibs/#{abi} -lruby"
  # Without this, the extension has the path of a folder on this computer.
  config["RPATHFLAG"] = ""
end
```
<!-- SPDX-SnippetEnd -->

Bundler loads this file in a module, and `Module.nesting.first` loads the ruby's file into the same one, so the Ruby that runs Bundler keeps its configuration.

## Compile the gems

Android runs an app's native code only from its native libraries, so an extension goes there, with a line in `outfit.links` that says where Ruby looks for it. `Ruby.install`, from the embedding guide, makes a link for each line.

1. List your gems in `program/Gemfile`:

   <!-- SPDX-SnippetBegin
   SPDX-SnippetCopyrightText: 2026 setdef
   SPDX-License-Identifier: MIT-0 -->
   ```ruby
   source "https://rubygems.org"

   gem "bcrypt"
   ```
   <!-- SPDX-SnippetEnd -->

2. Save this in your project's folder as `compile_gems.sh`:

   <!-- SPDX-SnippetBegin
   SPDX-SnippetCopyrightText: 2026 setdef
   SPDX-License-Identifier: MIT-0 -->
   ```sh
   #!/bin/sh
   # Compiles the gems of program/Gemfile for each ABI, and moves their
   # extensions to the app's native libraries.
   set -eu
   cd "$(dirname "$0")"
   project="$PWD"
   libraries=app/src/main/jniLibs
   links=ruby-android/outfit.links

   # Start without what the last run left.
   rm -rf program/bundle $libraries/*/libgem.*.so
   grep -v "$(printf '\tprogram/')" $links > $links.new
   mv $links.new $links

   for abi in arm64-v8a x86_64; do
     (cd program && ABI=$abi BUNDLE_PATH=bundle/$abi BUNDLE_FORCE_RUBY_PLATFORM=true \
       bundle install --standalone --target-rbconfig="$project/android_rbconfig.rb")
     find program/bundle/$abi -path '*/extensions/*' -name '*.so' | while read -r path; do
       name="libgem.$(echo "${path#*/extensions/*/*/*/}" | tr / .)"
       mv "$path" "$libraries/$abi/$name"
       printf '%s\t%s\t%s\n' "$abi" "$name" "$path" >> $links
     done
   done
   ```
   <!-- SPDX-SnippetEnd -->

3. Run it:

   ```sh
   sh compile_gems.sh
   ```

4. Pack Ruby's library and your code again, as in [Add your Ruby code](embed-in-an-android-app.md#add-your-ruby-code). The zip file then has the gems' Ruby code, and the lines that the script added to `outfit.links`.

Do the last two steps again whenever you change `Gemfile`, or the ruby in the app.

## Use a gem in the app

Load the gems for the phone's ABI at the top of `program/main.rb`, and then use one:

<!-- SPDX-SnippetBegin
SPDX-SnippetCopyrightText: 2026 setdef
SPDX-License-Identifier: MIT-0 -->
```ruby
abi = RbConfig::CONFIG["target_cpu"] == "aarch64" ? "arm64-v8a" : "x86_64"
require_relative "bundle/#{abi}/bundler/setup"
require "bcrypt"

password = BCrypt::Password.create("correct horse battery staple")
File.write(File.join(Dir.home, "output.txt"), "#{password.version} #{password == "correct horse battery staple"}\n")
```
<!-- SPDX-SnippetEnd -->

Pack your code again, run a debug build of the app, and read the file from your computer:

```sh
adb shell run-as com.example.hello cat files/output.txt
```

It has `2a true`: the version of the hash, and whether bcrypt recognized the password.

## Compile a gem that needs a library

A gem with an extension in C++, such as [unf_ext](https://rubygems.org/gems/unf_ext), needs the NDK's C++ library, `libc++_shared.so`. To have Gradle put it in the app, add this to the `defaultConfig` block of `app/build.gradle.kts`:

<!-- SPDX-SnippetBegin
SPDX-SnippetCopyrightText: 2026 setdef
SPDX-License-Identifier: MIT-0 -->
```kotlin
externalNativeBuild { cmake { arguments += "-DANDROID_STL=c++_shared" } }
```
<!-- SPDX-SnippetEnd -->

Without it, `require` raises `LoadError`, and says that `libc++_shared.so` wasn't found.

A library that isn't in the NDK, such as SQLite, is yours to compile, for each ABI.

## Gems this can't compile

Bundler compiles an extension for another platform only when an `extconf.rb` builds it, from C or C++.

> [!WARNING]
> When a gem builds its extension with a Rakefile, as digest-crc does, Bundler prints `--target-rbconfig is not yet supported for Rake extensions. Ignoring`, compiles the extension for your computer, and says `Bundle complete!`. The app can't load it. Look for that line in what Bundler prints.

A gem written in Rust doesn't compile this way.

Before you distribute the app, read [What is yours to look after](../explanation/licenses-in-a-ruby.md#what-is-yours-to-look-after): the notices in the ruby don't cover your gems.
