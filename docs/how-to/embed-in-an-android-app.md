# How to embed Ruby in an Android app

This guide shows you how to put Outfit's Android ruby in an app, and run a Ruby script in it. It works in an existing Android Studio or Gradle project whose module is `app`, in Kotlin. The commands are for macOS and Linux. The ruby has code for the ABIs `arm64-v8a` and `x86_64`, so it runs on phones and in emulators, and needs [Android 14 or later](../reference/releases.md#platforms).

Android installs an app's compiled code in one folder, and lets the app write its other files in another. Ruby expects both in one place. So the app unpacks Ruby's library into its files the first time it starts, with links there to the compiled code.

## Add the ruby to the project

Run these in the project's folder.

1. Download the ruby, check it, and unpack it:

   <!-- SPDX-SnippetBegin
   SPDX-SnippetCopyrightText: 2026 setdef
   SPDX-License-Identifier: MIT-0 -->
   ```sh
   curl -LO https://github.com/outfit-rb/builds/releases/download/v1.0.1/ruby-4.1.0.android.tar.gz
   curl -LO https://github.com/outfit-rb/builds/releases/download/v1.0.1/SHA256SUMS
   sha256sum -c --ignore-missing SHA256SUMS
   tar -xzf ruby-4.1.0.android.tar.gz
   ```
   <!-- SPDX-SnippetEnd -->

   If you want [the opt-in ruby](../reference/rubies.md#opt-in-rubies), its file and folder have `android_optin` in their names in place of `android`. Rename the folder to `ruby-android`, and the other steps are the same.

2. Put its native libraries, which are in `OutfittedRuby.aar`, among your app's:

   <!-- SPDX-SnippetBegin
   SPDX-SnippetCopyrightText: 2026 setdef
   SPDX-License-Identifier: MIT-0 -->
   ```sh
   unzip -q ruby-android/OutfittedRuby.aar 'jni/*' -d ruby-android
   mkdir -p app/src/main/jniLibs
   cp -R ruby-android/jni/arm64-v8a ruby-android/jni/x86_64 app/src/main/jniLibs/
   ```
   <!-- SPDX-SnippetEnd -->

   They are native libraries here, and not a dependency on the AAR, so that your C code can link with `libruby.so`.

## Add your Ruby code

Make a folder named `program` in the project's folder, and save this in it as `main.rb`:

<!-- SPDX-SnippetBegin
SPDX-SnippetCopyrightText: 2026 setdef
SPDX-License-Identifier: MIT-0 -->
```ruby
require "json"

facts = { ruby: RUBY_DESCRIPTION, encoding: Encoding.default_external, home: Dir.home }
File.write(File.join(Dir.home, "output.json"), JSON.generate(facts))
```
<!-- SPDX-SnippetEnd -->

Android discards what an app prints, so this script writes a file.

If your code uses gems, install them into that folder from a `Gemfile` there, with a ruby of the same version on your computer. [Install one with mise](install-with-mise.md), and run `bundle install --standalone` in the folder. Then start `main.rb` with `require_relative "bundle/bundler/setup"`. That compiles a gem's C extension for your computer, so if a gem has one, [compile the gems for Android](compile-a-gem-for-android.md) instead.

Pack Ruby's library and your code into one asset, and do it again whenever either changes:

<!-- SPDX-SnippetBegin
SPDX-SnippetCopyrightText: 2026 setdef
SPDX-License-Identifier: MIT-0 -->
```sh
mkdir -p app/src/main/assets
rm -f app/src/main/assets/ruby.zip
(cd ruby-android && zip -qr ../app/src/main/assets/ruby.zip lib libexec outfit.links)
zip -qr app/src/main/assets/ruby.zip program
```
<!-- SPDX-SnippetEnd -->

One zip file keeps every name as it is. Android's build tools leave out an asset whose name begins with a period, and a folder whose name begins with an underscore, and a gem may have either.

## Set up the build

In `app/build.gradle.kts`, add these to the `android` block:

<!-- SPDX-SnippetBegin
SPDX-SnippetCopyrightText: 2026 setdef
SPDX-License-Identifier: MIT-0 -->
```kotlin
defaultConfig {
    minSdk = 34
    ndk { abiFilters += listOf("arm64-v8a", "x86_64") }
}
packaging { jniLibs { useLegacyPackaging = true } }
externalNativeBuild { cmake { path = file("src/main/cpp/CMakeLists.txt") } }
```
<!-- SPDX-SnippetEnd -->

> [!WARNING]
> Don't set `minSdk` below 34. Gradle builds such an app without an error, and the app can't load Ruby on Android 13 or earlier.

With `useLegacyPackaging`, Android unpacks the native libraries into a folder when it installs the app. Ruby needs them as files, because it opens each extension by its path.

Save this as `app/src/main/cpp/CMakeLists.txt`:

<!-- SPDX-SnippetBegin
SPDX-SnippetCopyrightText: 2026 setdef
SPDX-License-Identifier: MIT-0 -->
```cmake
cmake_minimum_required(VERSION 3.22)
project(run_ruby C)

set(ruby ${CMAKE_SOURCE_DIR}/../../../../ruby-android)
file(GLOB headers ${ruby}/include/ruby-*)
if(ANDROID_ABI STREQUAL arm64-v8a)
  set(platform aarch64-linux-android)
else()
  set(platform x86_64-linux-android)
endif()

add_library(run_ruby SHARED run_ruby.c)
target_include_directories(run_ruby PRIVATE ${headers} ${headers}/${platform})
target_link_libraries(run_ruby ${CMAKE_SOURCE_DIR}/../jniLibs/${ANDROID_ABI}/libruby.so)
```
<!-- SPDX-SnippetEnd -->

If your Ruby code opens connections, `AndroidManifest.xml` needs the permission for them:

<!-- SPDX-SnippetBegin
SPDX-SnippetCopyrightText: 2026 setdef
SPDX-License-Identifier: MIT-0 -->
```xml
<uses-permission android:name="android.permission.INTERNET" />
```
<!-- SPDX-SnippetEnd -->

## Start Ruby

1. Save this as `app/src/main/cpp/run_ruby.c`. The name of the function has your Kotlin package in it, here `com.example.hello`:

   <!-- SPDX-SnippetBegin
   SPDX-SnippetCopyrightText: 2026 setdef
   SPDX-License-Identifier: MIT-0 -->
   ```c
   #include <jni.h>
   #include <limits.h>
   #include <stdio.h>
   #include <stdlib.h>
   #include <ruby.h>

   RUBY_EXTERN const char *ruby_embed_libruby_path;

   JNIEXPORT jint JNICALL
   Java_com_example_hello_Ruby_run(JNIEnv *env, jclass type, jstring files, jstring cache, jstring script)
   {
       static char libruby[PATH_MAX];
       const char *home = (*env)->GetStringUTFChars(env, files, NULL);
       const char *temporary = (*env)->GetStringUTFChars(env, cache, NULL);
       char *arguments[] = { "ruby", (char *)(*env)->GetStringUTFChars(env, script, NULL), NULL };
       char **argv = arguments;
       int argc = 2;

       /* Ruby finds its standard library from here. */
       snprintf(libruby, sizeof libruby, "%s/ruby/lib/libruby.so", home);
       ruby_embed_libruby_path = libruby;

       setenv("HOME", home, 1);
       setenv("TMPDIR", temporary, 1);

       ruby_sysinit(&argc, &argv);
       RUBY_INIT_STACK;
       ruby_init();
       return ruby_run_node(ruby_options(argc, argv));
   }
   ```
   <!-- SPDX-SnippetEnd -->

   Android starts an app with no `HOME`. If you don't set it, `ENV["HOME"]` is `nil`, so code such as `ENV["HOME"].chomp` raises `NoMethodError`, and `File.expand_path("~")` is `/data`.

2. Save this as `Ruby.kt`, with the rest of your Kotlin code:

   <!-- SPDX-SnippetBegin
   SPDX-SnippetCopyrightText: 2026 setdef
   SPDX-License-Identifier: MIT-0 -->
   ```kotlin
   package com.example.hello

   import android.content.Context
   import android.os.Build
   import android.system.Os
   import java.io.File
   import java.util.zip.ZipInputStream

   object Ruby {
       init { System.loadLibrary("run_ruby") }

       @JvmStatic external fun run(files: String, cache: String, script: String): Int

       /** Puts Ruby's library in the app's files, with links there to the native libraries. */
       fun install(context: Context) {
           val ruby = File(context.filesDir, "ruby")
           val update = context.packageManager.getPackageInfo(context.packageName, 0).lastUpdateTime.toString()
           val installed = File(ruby, "installed")
           if (installed.exists() && installed.readText() == update) return

           ruby.deleteRecursively()
           unpack(context, ruby)
           val libraries = context.applicationInfo.nativeLibraryDir
           File(ruby, "outfit.links").forEachLine { line ->
               val (abi, name, path) = line.split("\t")
               if (abi == Build.SUPPORTED_ABIS.first()) link("$libraries/$name", File(ruby, path))
           }
           link("$libraries/librubyexe.so", File(ruby, "bin/ruby"))
           installed.writeText(update)
       }

       private fun unpack(context: Context, folder: File) {
           ZipInputStream(context.assets.open("ruby.zip")).use { zip ->
               generateSequence { zip.nextEntry }.filterNot { it.isDirectory }.forEach { entry ->
                   val file = File(folder, entry.name)
                   file.parentFile!!.mkdirs()
                   file.outputStream().use { zip.copyTo(it) }
               }
           }
       }

       private fun link(target: String, path: File) {
           path.parentFile!!.mkdirs()
           Os.symlink(target, path.path)
       }
   }
   ```
   <!-- SPDX-SnippetEnd -->

   Android puts the native libraries in another folder each time the app is updated, so `install` makes the links again after an update. The last link, `bin/ruby`, is to Ruby's program, which lets your code start another Ruby with `system(RbConfig.ruby, "script.rb")`.

3. Start Ruby once, on a thread of its own, with a stack of 8 MB. In your activity's `onCreate`, for example:

   <!-- SPDX-SnippetBegin
   SPDX-SnippetCopyrightText: 2026 setdef
   SPDX-License-Identifier: MIT-0 -->
   ```kotlin
   Thread(null, {
       Ruby.install(this)
       val status = Ruby.run(filesDir.path, cacheDir.path, "$filesDir/ruby/program/main.rb")
       Log.i("Hello", "Ruby ended with status $status")
   }, "ruby", 8L shl 20).start()
   ```
   <!-- SPDX-SnippetEnd -->

   Android creates an activity again when the person turns the phone, so start the thread only the first time. After `ruby_run_node` returns, Ruby can't start again in the same process.

Run a debug build of the app, then read the file from your computer:

```sh
adb shell run-as com.example.hello cat files/output.json
```

It has Ruby's version, then `"encoding":"UTF-8"`, and `"home":"/data/user/0/com.example.hello/files"`. If the file isn't there, `adb logcat -s Hello` shows the status Ruby ended with.

## What works differently on Android

- **Scripts your app writes can't run as programs.** `system("./script.sh")` fails, since Android refuses to execute a file that an app wrote. Give the script to its interpreter instead: `system("/system/bin/sh", "script.sh")`, or `system(RbConfig.ruby, "script.rb")`.
- **Ruby starts without a JIT.** Turn one on with `RubyVM::YJIT.enable`.
- **OpenSSL trusts [the certificates in the ruby](../reference/rubies.md#ca-certificates),** and not the ones a person added in Android's settings. If your app connects to a server whose certificate comes from another authority, name a PEM file with [`ruby_embed_ssl_cert_file`](../reference/patches.md#ruby_embed_ssl_cert_file), as `run_ruby.c` does with `ruby_embed_libruby_path`.

[Ruby's guide to its C API](https://docs.ruby-lang.org/en/master/extension_rdoc.html) covers calling Ruby's methods from C. Call it only from the thread that started Ruby.

Before you distribute the app, read [Licenses in a ruby](../explanation/licenses-in-a-ruby.md).
