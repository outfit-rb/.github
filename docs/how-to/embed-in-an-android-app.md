# How to embed a ruby in an Android app

In this guide you put Outfit's Android ruby into a Gradle project, so that the app runs Ruby code on phones and emulators with `arm64-v8a` or `x86_64`. You need an app module with native code, built with the NDK, that you call through JNI.

## Add the AAR

Download `ruby-VERSION.android.tar.gz` from [the newest release](https://github.com/outfit-rb/builds/releases/latest), and unpack it. Add `ruby-android/OutfittedRuby.aar` to the app module's dependencies. It holds CRuby's shared library, `libruby.so`, the `ruby` program, as `librubyexe.so`, and each of CRuby's extensions, as native libraries for both ABIs, which the package installer extracts.

## Ship the ruby's root

`ruby-android` is the ruby's root: beside the AAR, it holds `bin/`, `include/`, `lib/`, `libexec/`, `notices/`, and `outfit.links`. Pack `bin/`, `lib/`, `libexec/`, and `outfit.links` into the app as an asset, and unpack them into a folder in the app's storage, such as `filesDir/ruby`, the first time the app starts.

## Link the ruby's files to the extracted libraries

The package installer extracts native libraries into a folder it chooses anew with each install, so CRuby's library and its extensions can't sit where CRuby looks for them. `outfit.links` lists them, a line each: the ABI, the native library's file name, and the path under the root, separated by tabs. At every start, for each line of the device's ABI, make the path under the root a symbolic link to that file in the app's `nativeLibraryDir`, replacing any link from an earlier install.

Make `bin/ruby` under the root a link to `librubyexe.so` in `nativeLibraryDir` the same way. `outfit.links` doesn't list it, and `RbConfig.ruby` gives that path, where a program that starts `ruby` looks for it.

## Compile against CRuby

Compile your native code with CRuby's headers on its include path: `include/ruby-4.1.0+8` from `ruby-android`, and, inside it, the folder for the ABI being built, `aarch64-linux-android` for `arm64-v8a` or `x86_64-linux-android` for `x86_64`. Link it against that ABI's `libruby.so`, which the AAR holds as `jni/arm64-v8a/libruby.so` and `jni/x86_64/libruby.so`.

## Start CRuby

Start CRuby on a thread you make with a large stack, such as 64 MB. Before CRuby starts, set `ruby_embed_libruby_path` to the root's `lib/libruby.so`, so that CRuby finds the ruby's standard library and certificates under the root:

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

Pass `argv` as the `ruby` command would take it, such as `{"ruby", "/data/user/0/com.example.app/files/ruby/main.rb"}`.

Android discards what your Ruby code writes to standard output and standard error in an app. To see it, send both to logcat, or read them from pipes.

## Run the commands of gems

Android runs only native libraries in an app, never a script among its files, so a gem's command in `bin/` can't be the wrapper, a Ruby file, that RubyGems wrote for it. To let a program run a gem's command, such as `rake`:

1. Move the wrapper RubyGems wrote for the command out of `bin/`, to a folder you choose in the root.
2. Make the command's path in `bin/` a link to `librubyexe.so` in `nativeLibraryDir`, as `bin/ruby` is.
3. Set `ruby_embed_source_path` to a function that, for the command's path in `bin/`, gives CRuby the path of the file you moved.

CRuby then reads the wrapper whenever it runs the command, and `$0` and `__FILE__` still hold the command's path. [What a program that embeds a patched ruby sets](../reference/patches.md#ruby_embed_source_path) describes `ruby_embed_source_path`.
