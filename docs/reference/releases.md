# What a release holds

A release of outfit-rb/builds has two rubies for every platform in [Platforms](#platforms), the default ruby and the opt-in ruby, all built from one version of Ruby. Every release stays on GitHub with all its files.

## Which version of Ruby a release has

Each release has rubies of the newest release of Ruby, and of no other version. When Ruby's maintainers release a newer version, such as 4.1.1 or 4.2.0, Outfit's next release has rubies of that one instead. No release has rubies of a preview of a later version, such as 4.2.0-preview1: [Outfit's rubies of Ruby's master](../how-to/run-on-rubys-master.md) are for trying what comes next.

Once a release has rubies of a newer version of Ruby, no later release has rubies of an earlier one. So you get a fix in Ruby, a security fix included, in the release of Outfit whose rubies are of the version of Ruby with the fix: to get it, move to that release.

## Versions

A release's tag is Outfit's version, such as `v1.3.0`. Each file's name has the version of Ruby its ruby is built from, such as `4.1.0-preview2`. [`CHANGELOG.md`](https://github.com/outfit-rb/builds/blob/trunk/CHANGELOG.md) says which changes from one release to the next are minor and which are major.

## Platforms

| Platform, as RubyGems names it | Word in file names | Archive holds | Runs on |
| - | - | - | - |
| `arm64-darwin` | `macos` | a ruby folder | macOS 26.0 and later |
| `x86_64-linux` | `x86_64_linux` | a ruby folder | glibc 2.28 and later |
| `aarch64-linux` | `arm64_linux` | a ruby folder | glibc 2.39 and later; the opt-in ruby, glibc 2.28 and later |
| `x86_64-linux-musl` | `x86_64_linux_musl` | a ruby folder | musl |
| `aarch64-linux-musl` | `arm64_linux_musl` | a ruby folder | musl |
| `x64-mingw-ucrt` | `x86_64_windows` | a ruby folder | Windows |
| `aarch64-mingw-ucrt` | `arm64_windows` | a ruby folder | Windows |
| iOS | `ios` | an XCFramework, with the rest of Ruby in each slice | iOS and iPadOS 15.0 and later, and the Simulator |
| Android | `android` | an AAR, with the rest of Ruby beside it | `arm64-v8a` and `x86_64`, API level 26 and later |

Each platform has two rubies. The default ruby's word is the platform's word in the table, such as `x86_64_linux`. The opt-in ruby's word is the platform's word with `_optin` after it, such as `x86_64_linux_optin`. [Licenses](#licenses) says what each ruby holds.

## Files

For the ruby of Ruby `VERSION` whose word is `WORD`, a release holds:

| File | What it is |
| - | - |
| `ruby-VERSION.WORD.tar.gz` | the ruby, in one folder named `ruby-WORD` |
| `ruby-VERSION.WORD.notices.txt` | every component of the ruby, with its license and the license's text |
| `ruby-VERSION.WORD.spdx.json` | an SPDX 2.3 software bill of materials: every file of the ruby with its checksums, the components it was built from with their versions, and the libraries each compiled file needs |
| `ruby-VERSION.WORD.sources.tar.gz` | the source that the licenses of the ruby's code ask it to carry: the source of each LGPL library in the ruby, and how Outfit's build compiled it, and for one linked into `bin/ruby`, the rest of `bin/ruby`'s object code and how to link it again; in a Windows ruby, also the files of Ruby's source whose code is under `GPL-1.0-or-later OR Artistic-1.0-Perl`, and the gem win32ole's `.gem`; only for a Windows ruby, and for an opt-in ruby that holds an LGPL library |

For example, the x86_64 glibc Linux rubies of the newest release, the default ruby's files first:

```text
ruby-4.1.0-preview2.x86_64_linux.tar.gz
ruby-4.1.0-preview2.x86_64_linux.notices.txt
ruby-4.1.0-preview2.x86_64_linux.spdx.json
ruby-4.1.0-preview2.x86_64_linux_optin.tar.gz
ruby-4.1.0-preview2.x86_64_linux_optin.notices.txt
ruby-4.1.0-preview2.x86_64_linux_optin.spdx.json
ruby-4.1.0-preview2.x86_64_linux_optin.sources.tar.gz
```

## A ruby folder

On macOS, Linux, and Windows, the folder holds:

| Path | What it is |
| - | - |
| `bin/` | `ruby` (`ruby.exe` and `rubyw.exe` on Windows), and the commands of Ruby's default and bundled gems, such as `gem`, `bundle`, and `irb`; on Windows, also Ruby's DLL, such as `x64-ucrt-ruby410.dll`, and the DLLs a gem's native extension can import that Windows lacks: `libz-1.dll` and `libffi-8.dll`, and on ARM64 `libc++.dll` and `libunwind.dll` |
| `lib/` | Ruby's shared library, Ruby's standard library and gems, and static libraries of OpenSSL and libyaml; this ruby's `bin/gem` installs gems here too |
| `include/` | the headers of Ruby, OpenSSL, and libyaml, against which a gem's native extension is compiled |
| `libexec/cert.pem` | on macOS and Linux, [the CA certificates](#licenses), which the ruby's OpenSSL trusts when the computer has no CA certificate file, unless you set `SSL_CERT_FILE` or `SSL_CERT_DIR`; a program that embeds the ruby can name another file with [`ruby_embed_ssl_cert_file`](patches.md#ruby_embed_ssl_cert_file) |
| `lib/ruby/ABI/etc/ssl/cert.pem` | on Windows, [the CA certificates](#licenses), which the ruby's OpenSSL trusts unless you set `SSL_CERT_FILE` or `SSL_CERT_DIR`, or a program that embeds the ruby names another with [`ruby_embed_ssl_cert_file`](patches.md#ruby_embed_ssl_cert_file); `ABI` is the folder of Ruby's standard library, as in `lib/ruby/4.1.0+8/etc/ssl/cert.pem` |
| `notices/NOTICES.txt` | the same notices as the release's `notices.txt` |
| `notices/sbom.spdx.json` | the same bill of materials as the release's `spdx.json` |
| `notices/sources/` | in a Windows ruby, and in an opt-in ruby that holds an LGPL library, the same files as the release's `sources.tar.gz` |
| `RUBY_DESCRIPTION` | the ruby's `RUBY_DESCRIPTION`, such as `ruby 4.1.0preview2 (2026-12-08 master 30054fe83a)` |

The ruby runs from any folder it is unpacked or moved to.

On Windows, a gem's extension finds the DLLs in `bin\` when `bin\ruby.exe` loads it, or a program that embeds Ruby's DLL and runs from `bin\`, or a program elsewhere that gives `bin\` to [`SetDllDirectoryW`](https://learn.microsoft.com/en-us/windows/win32/api/winbase/nf-winbase-setdlldirectoryw) before it loads Ruby's DLL. Windows doesn't look for them beside the extension, and a program that only loads Ruby's DLL by its full path doesn't find them.

## The iOS archive

`ruby-ios`, or `ruby-ios_optin` for the opt-in ruby, holds `OutfittedRuby.xcframework`, `notices/`, and `RUBY_DESCRIPTION`. The XCFramework has a slice for devices, `ios-arm64`, and one for the Simulator, `ios-arm64-simulator`. Each slice holds:

| Path | What it is |
| - | - |
| `OutfittedRuby.framework` | Ruby's shared library, under the install name `@rpath/OutfittedRuby.framework/OutfittedRuby`, and its headers |
| `lib/ruby/` | Ruby's standard library and gems, with each extension a dynamic library at its path |
| `include/` | the headers of Ruby, OpenSSL, and libyaml |
| `libexec/cert.pem` | [the CA certificates](#licenses), which the ruby's OpenSSL trusts unless the app names another file with [`ruby_embed_ssl_cert_file`](patches.md#ruby_embed_ssl_cert_file), or sets `SSL_CERT_FILE` or `SSL_CERT_DIR` |
| `outfit.links` | a line for Ruby's library and each extension: the name of the framework to make it into in an app, a tab, and its path in the slice |
| `privacy/` | `NAME.xcprivacy`, the privacy manifest for the framework `NAME`, for each extension built with a library that Apple asks a privacy manifest for |

The first line of `outfit.links` is `OutfittedRuby`, a tab, and `lib/libruby.dylib`. Each other line has the form:

```text
outfittedrubyext.continuation.bundle	lib/ruby/4.1.0+8/arm64-darwin/continuation.bundle
```

## The Android archive

`ruby-android`, or `ruby-android_optin` for the opt-in ruby, holds:

| Path | What it is |
| - | - |
| `OutfittedRuby.aar` | Ruby's shared library, `libruby.so`, the `ruby` program, `librubyexe.so`, and each of Ruby's extensions, as native libraries for `arm64-v8a` and `x86_64` |
| `bin/`, `include/`, `lib/`, `libexec/cert.pem`, `notices/` | as in a ruby folder, for both ABIs: each ABI's folder under `lib/ruby` has its platform's name; `bin/` holds the gems' commands, and not `ruby`, which is `librubyexe.so` in the AAR |
| `outfit.links` | a line for Ruby's library and each extension, for each ABI: the ABI, the native library's file name, and its path under the ruby's root, separated by tabs |
| `RUBY_DESCRIPTION` | as in a ruby folder |

For example:

```text
arm64-v8a	libruby.so	lib/libruby.so
arm64-v8a	liboutfittedrubyext.4.1.0+8.aarch64-linux-android.continuation.so	lib/ruby/4.1.0+8/aarch64-linux-android/continuation.so
```

## Licenses

Every ruby contains CRuby, under its license, and libraries compiled into its files or shipped beside them, under theirs; its notices list each one.

- **The default ruby** holds only code whose licenses ask nothing of whoever ships the ruby beyond its `notices` folder.
- **The opt-in ruby** holds everything the default ruby does, plus code under licenses that ask more: libxcrypt, for more `String#crypt` hash formats, which only the glibc Linux rubies hold; and, in `arm64_linux_optin`, glibc 2.28's start code, which its `bin/ruby` holds under the LGPL and which lets it run on glibc 2.28, where `arm64_linux` needs glibc 2.39. On every other platform, the opt-in ruby holds the same files as the default ruby.

Both rubies run every program and gem, and contain the same CA certificates: the Common CA Database's root certificates that Mozilla trusts for TLS, as rustls publishes them in webpki-root-certs, under CDLA-Permissive-2.0, whose license asks only that its text come with the certificates. [About the two rubies and their licenses](../explanation/licenses-in-a-ruby.md) explains why there are two. The notices don't cover the gems you install into a ruby, or a program you ship it with.
