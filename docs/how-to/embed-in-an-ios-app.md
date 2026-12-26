# How to embed Ruby in an iOS app

This guide shows you how to put Outfit's iOS ruby in an app for iPhone and iPad, and run a Ruby script in it. It works in an existing Xcode project, in Swift or Objective-C. You need a Mac with Apple silicon and Xcode, and a deployment target of iOS 15 or later.

An iOS app can load compiled code only from frameworks in its bundle. So Ruby's library is a framework that you add to your target, and a build phase makes a framework of each of the ruby's other libraries, most of which are Ruby's extensions.

## Add the ruby to the project

1. Download the ruby, check it, and unpack it:

   ```console
   % curl -LO https://github.com/outfit-rb/builds/releases/download/v1.0.0/ruby-4.1.0.ios.tar.gz
   % curl -LO https://github.com/outfit-rb/builds/releases/download/v1.0.0/SHA256SUMS
   % sha256sum -c --ignore-missing SHA256SUMS
   ruby-4.1.0.ios.tar.gz: OK
   % tar -xzf ruby-4.1.0.ios.tar.gz
   ```

   If you want [the opt-in ruby](../reference/rubies.md#opt-in-rubies), its file and folder have `ios_optin` in their names in place of `ios`. The other steps are the same.

2. Move `ruby-ios/OutfittedRuby.xcframework` into your project's folder, beside its `.xcodeproj`, and drag it into the project in Xcode.
3. In your target's **General** settings, under **Frameworks, Libraries, and Embedded Content**, set `OutfittedRuby.xcframework` to **Embed & Sign**.
4. In the target's **Build Settings**:
   - Set **User Script Sandboxing** (`ENABLE_USER_SCRIPT_SANDBOXING`) to **No**. The build phase writes into the app's bundle, which the sandbox forbids.
   - Add `$(BUILT_PRODUCTS_DIR)/OutfittedRuby.framework/Headers` to **Header Search Paths** (`HEADER_SEARCH_PATHS`).

## Add your Ruby code

Make a folder named `program` beside the `.xcodeproj`, and don't add it to the target: the build phase copies it into the app. Save this in it as `main.rb`:

<!-- SPDX-SnippetBegin
SPDX-SnippetCopyrightText: 2026 setdef
SPDX-License-Identifier: MIT-0 -->
```ruby
require "json"

puts RUBY_DESCRIPTION
puts JSON.generate(encoding: Encoding.default_external, folder: __dir__)
```
<!-- SPDX-SnippetEnd -->

If your code uses gems, install them into that folder from a `Gemfile` there, with a macOS ruby of the same version. [Install one with mise](install-with-mise.md), and run `bundle install --standalone` in the folder. Then start `main.rb` with `require_relative "bundle/bundler/setup"`. That compiles a gem's C extension for your Mac, so if a gem has one, [compile the gems for iOS](compile-a-gem-for-ios.md) instead.

## Add the build phase

In the target's **Build Phases**, add a **New Run Script Phase**, and put it after **Embed Frameworks**. Turn off **Based on dependency analysis**, and give it this script:

<!-- SPDX-SnippetBegin
SPDX-SnippetCopyrightText: 2026 setdef
SPDX-License-Identifier: MIT-0 -->
```sh
set -eu
slice="$PROJECT_DIR/OutfittedRuby.xcframework/ios-arm64"
platform=iPhoneOS
if [ "$PLATFORM_NAME" = iphonesimulator ]; then
  slice="$slice-simulator"
  platform=iPhoneSimulator
fi
app="$TARGET_BUILD_DIR/$UNLOCALIZED_RESOURCES_FOLDER_PATH"
frameworks="$TARGET_BUILD_DIR/$FRAMEWORKS_FOLDER_PATH"

# Ruby's library, its CA certificates, and your code.
rsync -a --delete "$slice/lib" "$slice/libexec" "$PROJECT_DIR/program" "$app/"
links="$TARGET_TEMP_DIR/outfit.links"
cp "$slice/outfit.links" "$links"

# The gems compiled for this slice, if you have any, and a line for each extension.
gems="$PROJECT_DIR/gems/$(basename "$slice")"
if [ -d "$gems" ]; then
  rsync -a --delete "$gems/" "$app/program/bundle/"
  (cd "$app" && find program/bundle -path '*/extensions/*' -name '*.bundle') | while read -r path; do
    printf 'gem.%s\t%s\n' "$(echo "${path#*/extensions/*/*/*/}" | tr '/_' '.-')" "$path"
  done >> "$links"
fi

# Each other library becomes a framework, with a link where Ruby looks for it.
while IFS="$(printf '\t')" read -r name path; do
  framework="$frameworks/$name.framework"
  if [ "$name" != OutfittedRuby ]; then
    mkdir -p "$framework"
    mv -f "$app/$path" "$framework/$name"
    cat > "$framework/Info.plist" <<PLIST
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
  <key>CFBundleExecutable</key><string>$name</string>
  <key>CFBundleIdentifier</key><string>$PRODUCT_BUNDLE_IDENTIFIER.$name</string>
  <key>CFBundleInfoDictionaryVersion</key><string>6.0</string>
  <key>CFBundleName</key><string>$name</string>
  <key>CFBundlePackageType</key><string>FMWK</string>
  <key>CFBundleShortVersionString</key><string>1.0</string>
  <key>CFBundleSupportedPlatforms</key><array><string>$platform</string></array>
  <key>CFBundleVersion</key><string>1</string>
  <key>MinimumOSVersion</key><string>15.0</string>
</dict>
</plist>
PLIST
    if [ -f "$slice/privacy/$name.xcprivacy" ]; then
      cp "$slice/privacy/$name.xcprivacy" "$framework/PrivacyInfo.xcprivacy"
    fi
    if [ "${CODE_SIGNING_ALLOWED:-NO}" = YES ]; then
      codesign --force --sign "${EXPANDED_CODE_SIGN_IDENTITY:--}" "$framework"
    fi
  fi
  up="$(dirname "$path" | sed 's:[^/][^/]*:..:g')"
  ln -sf "$up/Frameworks/$name.framework/$name" "$app/$path"
done < "$links"
```
<!-- SPDX-SnippetEnd -->

Each line of `outfit.links` has the name of a framework and the path where Ruby looks for the library. The script moves the library into the framework, signs it with your app's identity, and leaves a link at the path.

> [!WARNING]
> If you change the script, have it still make a framework for every line. An app without an extension's framework fails when it requires that extension. In the opt-in ruby, one line is for GMP, which Ruby's library needs: an app without `OutfittedRubyGMP.framework` ends as it starts.

## Start Ruby

1. Add a C file to the target, `run_ruby.c`:

   <!-- SPDX-SnippetBegin
   SPDX-SnippetCopyrightText: 2026 setdef
   SPDX-License-Identifier: MIT-0 -->
   ```c
   #include <limits.h>
   #include <locale.h>
   #include <stdio.h>
   #include <stdlib.h>
   #include <ruby.h>
   #include "run_ruby.h"

   RUBY_EXTERN const char *ruby_embed_libruby_path;

   int
   run_ruby(const char *folder, const char *script)
   {
       static char libruby[PATH_MAX];
       char *arguments[] = { "ruby", (char *)script, NULL };
       char **argv = arguments;
       int argc = 2;

       snprintf(libruby, sizeof libruby, "%s/lib/libruby.dylib", folder);
       ruby_embed_libruby_path = libruby;
       setenv("LANG", "en_US.UTF-8", 0);
       setlocale(LC_CTYPE, "");

       ruby_sysinit(&argc, &argv);
       RUBY_INIT_STACK;
       ruby_init();
       return ruby_run_node(ruby_options(argc, argv));
   }
   ```
   <!-- SPDX-SnippetEnd -->

   Its header is `run_ruby.h`:

   <!-- SPDX-SnippetBegin
   SPDX-SnippetCopyrightText: 2026 setdef
   SPDX-License-Identifier: MIT-0 -->
   ```c
   int run_ruby(const char *folder, const char *script);
   ```
   <!-- SPDX-SnippetEnd -->

   The two lines about the locale make Ruby's encodings UTF-8. iOS starts an app with no `LANG`, and without both lines Ruby takes US-ASCII for its default external and filesystem encodings, so a path with other characters comes back as bytes.

2. Import the header where your code can see it. In Swift, that is the project's bridging header:

   <!-- SPDX-SnippetBegin
   SPDX-SnippetCopyrightText: 2026 setdef
   SPDX-License-Identifier: MIT-0 -->
   ```c
   #include "run_ruby.h"
   ```
   <!-- SPDX-SnippetEnd -->

3. Start Ruby once, on a thread of its own, with a stack of 8 MB. A new thread otherwise has 512 KB, too little for deeply nested Ruby code, and Ruby on the main thread would keep the app from answering touches.

   <!-- SPDX-SnippetBegin
   SPDX-SnippetCopyrightText: 2026 setdef
   SPDX-License-Identifier: MIT-0 -->
   ```swift
   let ruby = Thread {
       let app = Bundle.main.bundlePath
       let status = run_ruby(app, app + "/program/main.rb")
       print("Ruby ended with status \(status)")
   }
   ruby.stackSize = 8 << 20
   ruby.start()
   ```
   <!-- SPDX-SnippetEnd -->

Run the app. Xcode's console shows Ruby's version, a line of JSON with `"encoding":"UTF-8"` and the folder of your code in the app, and then `Ruby ended with status 0`.

## Call Ruby from your app

`run_ruby` runs one script to its end. To call Ruby from Swift as the app runs, give Ruby something to do for as long as the app lives, such as a loop that takes work from a queue, and call Ruby's C API only from the thread that started it. After `ruby_run_node` returns, Ruby can't start again in the same process.

[Ruby's guide to its C API](https://docs.ruby-lang.org/en/master/extension_rdoc.html) covers calling methods and converting objects.

## Trust your own CA certificates

Ruby's OpenSSL trusts [the certificates in the ruby](../reference/rubies.md#ca-certificates), and can't read the ones a person added in iOS' settings. If your app connects to a server whose certificate comes from another authority, put a PEM file in your `program` folder, and name it before `ruby_sysinit`:

<!-- SPDX-SnippetBegin
SPDX-SnippetCopyrightText: 2026 setdef
SPDX-License-Identifier: MIT-0 -->
```c
RUBY_EXTERN const char *ruby_embed_ssl_cert_file;
```
<!-- SPDX-SnippetEnd -->

[`ruby_embed_ssl_cert_file`](../reference/patches.md#ruby_embed_ssl_cert_file) has the details.

## What doesn't work on iOS

- An app can't start another program, so [`system`, `Process.spawn`, and `fork` fail](../reference/rubies.md#on-ios).
- The Simulator runs commands that you give to backticks and `IO.popen`, and an iPhone doesn't, so don't take the Simulator's word for them.
- Ruby starts in the folder `/`. Find your files from `__dir__`.
- The app's bundle is read-only. Write files under `Dir.home` or `Dir.tmpdir`.
- Ruby has no JIT there, since iOS doesn't let an app run code that it writes.

Before you submit the app, read [Licenses in a ruby](../explanation/licenses-in-a-ruby.md).
