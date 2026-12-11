# How to embed a ruby in an iOS app

In this guide you put Outfit's iOS ruby into an Xcode project, so that the app runs Ruby code on iPhone, iPad, and the Simulator. You need an app target you build with Xcode on a Mac, and native code (C, Objective-C, or Swift through a bridging header) that can call C.

## Add CRuby's framework

Download `ruby-VERSION.ios.tar.gz` from [the newest release](https://github.com/outfit-rb/builds/releases/latest), and unpack it. Add `ruby-ios/OutfittedRuby.xcframework` to the app target, and set it to **Embed & Sign**. Xcode takes its `ios-arm64` slice for a device and its `ios-arm64-simulator` slice for the Simulator.

Each slice holds, beside `OutfittedRuby.framework`, the rest of the ruby for that slice: `lib/ruby`, `libexec/cert.pem`, `include/`, `outfit.links`, and `privacy/`. [What a release holds](../reference/releases.md#the-ios-archive) describes each.

## Put the ruby's root in the app

The ruby's root is the folder its `lib/` and `libexec/` are in. With a build phase, copy the slice's `lib/` and `libexec/` into one folder in the app's bundle, such as `Ruby/`, taking the slice for the platform Xcode builds: `ios-arm64` when `PLATFORM_NAME` is `iphoneos`, and `ios-arm64-simulator` when it is `iphonesimulator`. Leave out `include/`, which you need only to compile. The two slices' extensions are compiled for different platforms, so CRuby in an app built for one platform can't load the other slice's extensions.

## Give each extension a framework

iOS loads a dynamic library in an app only from a framework in the app's `Frameworks` folder. Each of CRuby's extensions is a dynamic library at its path under `lib/ruby`, where CRuby looks for it. So you make each one a framework, and its path in the ruby's root a symbolic link to that framework's binary, as Apple recommends in [Embedding nonstandard code structures in a bundle](https://developer.apple.com/documentation/xcode/embedding-nonstandard-code-structures-in-a-bundle) for code loaded by a path where code can't sit.

`outfit.links` lists CRuby's library and each extension, a line each: the framework's name, a tab, and the path under the slice:

```text
OutfittedRuby	lib/libruby.dylib
outfittedrubyext.continuation.bundle	lib/ruby/4.1.0+8/arm64-darwin/continuation.bundle
```

The first line is CRuby's library. `OutfittedRuby.framework` is already embedded, so in the ruby's root, make `lib/libruby.dylib` a relative symbolic link to the binary of `OutfittedRuby.framework` in the app's `Frameworks` folder.

For every other line, whose framework is `NAME` and whose extension is at `PATH`:

1. In each slice, make `NAME.framework`, with the extension's file as its binary, `NAME`, and set that binary's install name to `@rpath/NAME.framework/NAME` with `install_name_tool -id`.
2. Give the framework an `Info.plist` with the keys of `OutfittedRuby.framework`'s, `CFBundleExecutable` and `CFBundleName` set to `NAME`, and a `CFBundleIdentifier` that begins with your app's identifier and ends in `NAME`, with any character other than a letter, a digit, a hyphen, or a period replaced by a hyphen.
3. If the slice's `privacy/` holds `NAME.xcprivacy`, copy it into the framework as `PrivacyInfo.xcprivacy`.
4. Pack the two slices' frameworks into `NAME.xcframework` with `xcodebuild -create-xcframework`, and add it to the app target as **Embed & Sign**, without linking it: CRuby loads the extension itself.
5. In the ruby's root, replace the extension's file at `PATH` with a relative symbolic link to `Frameworks/NAME.framework/NAME` in the app's bundle, since iOS refuses a dynamic library outside a framework. The link dangles in the project, and leads to the framework once the app is built.

CRuby then finds each extension at the path it has in a desktop ruby, and iOS loads it from its framework.

## Start CRuby

Before CRuby starts, set `ruby_embed_libruby_path` to the full path of `lib/libruby.dylib` in the ruby's root in the app's bundle, so that CRuby takes its root from there instead of from where iOS put its framework. Then start CRuby with its embedding API, as a desktop program that embeds Ruby does. Add `OutfittedRuby.framework/Headers` to the target's **Header Search Paths**, so that the compiler finds CRuby's headers for `#include <ruby.h>`:

<!-- SPDX-SnippetBegin -->
<!-- SPDX-License-Identifier: MIT-0 -->
<!-- SPDX-SnippetCopyrightText: 2026 setdef -->
```c
#include <ruby.h>

extern const char *ruby_embed_libruby_path;

int run_ruby(const char *root_libruby, int argc, char **argv)
{
    ruby_embed_libruby_path = root_libruby;
    ruby_sysinit(&argc, &argv);
    RUBY_INIT_STACK;
    ruby_init();
    return ruby_run_node(ruby_options(argc, argv));
}
```
<!-- SPDX-SnippetEnd -->

Pass `argv` as the `ruby` command would take it, such as `{"ruby", "/path/to/main.rb"}`. [What a program that embeds a patched ruby sets](../reference/patches.md#ruby_embed_libruby_path) describes `ruby_embed_libruby_path`.

iOS discards what your Ruby code writes to standard output and standard error in an app. To see it, read both from pipes, or send them to the system log.
