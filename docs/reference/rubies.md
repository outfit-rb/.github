# Rubies

A ruby is CRuby with its standard library, its default and bundled gems, and the libraries its extensions need, in one folder that runs from wherever it is.

## On macOS, Linux, and Windows

### Layout

| Path | macOS and Linux | Windows |
| - | - | - |
| Ruby's program | `bin/ruby` | `bin\ruby.exe`, and `bin\rubyw.exe`, which doesn't open a console |
| The commands of Ruby's gems, such as `gem`, `bundle`, `irb`, and `rake` | `bin/` | `bin\`, as `.bat` and `.cmd` files |
| Ruby's shared library | `lib/libruby.4.1.dylib` or `lib/libruby.so.4.1` | `bin\x64-ucrt-ruby410.dll` or `bin\aarch64-ucrt-ruby410.dll` |
| The standard library and gems | `lib/ruby/` | `lib\ruby\` |
| Ruby's headers, and OpenSSL's and libyaml's | `include/` | `include\` |
| Static libraries of OpenSSL and libyaml, to compile gems against | `lib/` | `lib\` |
| CA certificates | `libexec/cert.pem` | `lib\ruby\VERSION\etc\ssl\cert.pem` |
| The notices, SBOM, and any sources | `notices/` | `notices\` |
| Ruby's version, date, and commit | `RUBY_DESCRIPTION` | `RUBY_DESCRIPTION` |

### Libraries it needs

A ruby needs only what its system provides: the C library on Linux, Apple's libraries on macOS, and Windows' DLLs. OpenSSL, libyaml, libffi, and zlib are compiled into the extensions that use them.

The Windows rubies also have DLLs that gems compiled with MSYS2 load: `libz-1.dll` and `libffi-8.dll`, and on ARM64 LLVM's C++ runtime, `libc++.dll` and `libunwind.dll`.

### What differs from a Ruby you compile

| | A ruby of Outfit's |
| - | - |
| `Integer` arithmetic on large numbers | uses Ruby's code, without GMP, so `Integer::GMP_VERSION` is undefined, except in [the opt-in rubies](#opt-in-rubies) |
| `ri` | can't show Ruby's documentation, which is left out; RubyGems adds that of the gems you install |
| Installed gems | go in the ruby's folder, unless `GEM_HOME` or an option says otherwise |
| [CA certificates](#ca-certificates) | come from the computer, or else from the ruby |
| [String and Array lengths in C](#string-and-array-lengths-on-windows) | are 64 bits on Windows, where a Ruby you compile with GCC or Clang has 32-bit ones |
| [`String#crypt`](#stringcrypt) | has its hash functions in the ruby on glibc Linux, and doesn't call the computer's libcrypt |
| `File.lchmod` | raises `NotImplementedError` on glibc Linux, where a Ruby compiled with a newer glibc, such as 2.39, has it. In outfit-rb/builds 0.5.4 and outfit-rb/builds-dev 0.4.7, the default ruby for ARM64 has it too |

[What the rubies fail, skip, or lack](ruby-spec.md) lists the examples of Ruby's specs that a ruby may fail or skip, and why.

## On iOS

The archive has `OutfittedRuby.xcframework`, with a slice for devices, `ios-arm64`, and one for the Simulator, `ios-arm64-simulator`. Each slice has:

| Path | Contents |
| - | - |
| `OutfittedRuby.framework` | Ruby's shared library, and its headers |
| `lib/ruby/` | the standard library and gems, with each extension a dynamic library that ends in `.bundle` |
| `libexec/cert.pem` | CA certificates |
| `include/` | Ruby's headers, where `mkmf` looks for them |
| `outfit.links` | a line for each dynamic library: the name of the framework it becomes in an app, a tab, and its path in the slice |
| `privacy/` | the privacy manifests that go in those frameworks, as `NAME.xcprivacy` |

The first line of `outfit.links` is for Ruby's library, which Ruby expects at `lib/libruby.dylib`. In [the opt-in ruby](#opt-in-rubies), the second is for GMP, and the other lines in both rubies are for Ruby's extensions.

An app on an iPhone can't start or replace a process, and neither can this ruby:

| Code | What it does |
| - | - |
| `fork`, `Process.daemon` | raise `NotImplementedError`; `Process.respond_to?(:fork)` is `false` |
| `Process.spawn` | raises `Errno::EPERM` |
| `system` | returns `nil` |
| backticks, `IO.popen` | give an empty output, and `$?` has the exit status 127 |
| `require "pty"` | raises `LoadError`; `require "expect"` works |

[What the rubies fail, skip, or lack](ruby-spec.md#ios) has every example that the iOS ruby may fail or skip.

## On Android

| Path | Contents |
| - | - |
| `OutfittedRuby.aar` | for each ABI, in `jni/ABI/`: Ruby's shared library, `libruby.so`; its program, `librubyexe.so`; and each extension |
| `lib/ruby/` | the standard library and gems, without the extensions |
| `libexec/cert.pem` | CA certificates |
| `include/` | Ruby's headers |
| `bin/` | the commands of Ruby's gems |
| `outfit.links` | a line for `libruby.so` and one for each extension, for each ABI: the ABI, a tab, the file's name in the AAR, a tab, and the path where Ruby looks for it |

Every native library is aligned for 16 KB pages.

## Opt-in rubies

Each platform's opt-in ruby has what its default ruby has, and more libraries, each in a file of its own:

| Opt-in ruby | GMP | libxcrypt |
| - | - | - |
| macOS | `lib/libgmp.10.dylib` | |
| glibc Linux | `lib/libgmp.so.10` | `lib/libcrypt.so.2` |
| musl Linux | `lib/libgmp.so.10` | |
| Windows | `bin\libgmp-10.dll` | |
| iOS | `lib/libgmp.dylib` in each slice, which `outfit.links` lists as the framework `OutfittedRubyGMP` | |
| Android | `libgmp.so` in the AAR, for each ABI | |

Ruby calls [GMP](https://gmplib.org/) to multiply and divide Integers of some hundreds of digits or more, and to convert them to and from strings. The results are the same as without it. `Integer::GMP_VERSION` is GMP's version, such as `"GMP 6.3.0"`.

Ruby calls [libxcrypt](https://github.com/besser82/libxcrypt) for [`String#crypt`](#stringcrypt), which then takes more kinds of salt than in the default ruby.

Ruby's library needs the libraries in the table, so an opt-in ruby doesn't start without them. On iOS, an app that lacks the framework `OutfittedRubyGMP` ends as it starts.

The opt-in ruby for ARM64 Linux with glibc also [runs with an older glibc](releases.md#platforms) than the default one.

The source of each library, with how to build and replace it, is in the ruby's `notices/sources`. [Two rubies for each platform](../explanation/licenses-in-a-ruby.md#two-rubies-for-each-platform) says why the default rubies lack them.

## JITs

| Platform | YJIT | ZJIT |
| - | - | - |
| macOS, Linux, Android | yes | yes |
| Windows | yes | no |
| iOS | no | no |

The Windows rubies of outfit-rb/builds 0.5.0 and earlier, and of outfit-rb/builds-dev before 0.4.1, have no YJIT.

Each JIT is off until you turn it on, with `--yjit` or `--zjit`, or with `RubyVM::YJIT.enable` or `RubyVM::ZJIT.enable` in a program that is running. If you give the option of a JIT that a ruby lacks, Ruby warns that it was built without that JIT, and runs your program without it.

Ruby's maintainers support YJIT on Windows only in builds made with Microsoft's compiler. Outfit builds its Windows rubies with GCC on x86-64 and Clang on ARM64, with [a patch](patches.md#compiling-ruby) that lets them have YJIT. If a program fails on Windows only when YJIT is on, run it without YJIT, and [report the problem to Outfit](../README.md#get-help), not to Ruby's maintainers.

## CA certificates

By default, OpenSSL trusts the certificates of the first of these that applies:

1. The file that a program that embeds Ruby names with [`ruby_embed_ssl_cert_file`](patches.md#ruby_embed_ssl_cert_file).
2. The file in `SSL_CERT_FILE` and the folder in `SSL_CERT_DIR`, when either variable is set and not empty. If the path leads nowhere, OpenSSL doesn't trust any certificate.
3. Except on iOS and Windows, the first of these files that Ruby can read:
   - `/etc/ssl/certs/ca-certificates.crt`
   - `/etc/pki/tls/certs/ca-bundle.crt`
   - `/etc/ssl/ca-bundle.pem`
   - `/etc/ssl/cert.pem`
4. The file in the ruby.

When `openssl.rb` falls back on the file in the ruby, it sets `SSL_CERT_FILE` to that file's path in Ruby's `ENV`, so every program that Ruby then starts inherits it.

The rubies never read the Windows certificate store or the macOS keychain. The file in a ruby is the set of root certificates that Mozilla trusts for TLS. It is as old as the ruby.

To trust another authority, such as a company's, put its certificate in one PEM file with the others you need, and name the file when you run your program: `SSL_CERT_FILE=/etc/company/roots.pem ruby app.rb`.

## String and Array lengths on Windows

`rb_len_t` is the C type of the lengths and indices of Strings and Arrays. In the Windows rubies it is 64 bits, as in the gems that rake-compiler-dock 1.13.0.rc2 compiles for Ruby 4.1. A `long` is 32 bits on Windows. After `require "rbconfig/sizeof"`, `RbConfig::SIZEOF["rb_len_t"]` is the width in bytes, 8.

In the Windows rubies of outfit-rb/builds before 0.5.0, `rb_len_t` is 32 bits.

> [!WARNING]
> Compile again each extension, and each program that embeds Ruby, that you compiled against a Ruby 4.1 with 32-bit lengths. Ruby loads such an extension without an error, and the extension then gets wrong lengths and indices, or crashes Ruby.

To compile gems again, see [Compile gems again on Windows](../how-to/install-a-native-gem.md#compile-gems-again-on-windows). C code that passes a `long *` for an `rb_len_t *` [has to change](patches.md#running-as-ruby-does-elsewhere) first. [Published gems are compiled for another Ruby](../explanation/changes-to-rubys-source.md#published-gems-are-compiled-for-another-ruby) says why the lengths are 64 bits.

## `String#crypt`

`String#crypt` is deprecated from Ruby 4.1.0, and warns each time you call it. Ruby's `NEWS.md` says that Ruby 4.2 won't have it.

| Ruby | Hash formats |
| - | - |
| the default rubies on glibc Linux | traditional and extended DES, MD5 (`$1$`), bcrypt (`$2a$`, `$2b$`, `$2x$`, and `$2y$`), SHA-256 (`$5$`), and SHA-512 (`$6$`) |
| the opt-in rubies on glibc Linux | the same, with the same hashes, and [libxcrypt](https://github.com/besser82/libxcrypt)'s others, such as yescrypt (`$y$`) |
| musl Linux | those of the default rubies on glibc Linux, from musl's `crypt(3)` |
| macOS and iOS | traditional DES |
| Windows and Android | none: the method raises `NotImplementedError` |

On glibc Linux, a salt of a format that the ruby lacks raises `Errno::EINVAL`.

> [!WARNING]
> On musl Linux, macOS, and iOS, a salt of a format that isn't in the ruby's row, such as `$y$`, doesn't raise an error. `crypt` takes the salt's first two characters as a DES salt, and returns a short hash that matches nothing made elsewhere.

On macOS, for example, a salt for SHA-512 gives a DES hash. `-W0` turns off Ruby's warnings:

```console
% ruby -W0 -e 'p "secret".crypt("$6$saltsalt$")'
"$6/iozuRTIzwY"
```

To hash passwords, use the gem [bcrypt](https://rubygems.org/gems/bcrypt) or [argon2](https://rubygems.org/gems/argon2), as `NEWS.md` recommends. RubyGems [compiles both](../how-to/install-a-native-gem.md) as it installs them. `NEWS.md` also lists [string-crypt](https://rubygems.org/gems/string-crypt), a gem that defines `String#crypt`, but its version 0.9.0 doesn't work with Ruby 4.1.

In outfit-rb/builds 0.5.4, and in outfit-rb/builds-dev 0.4.6 and 0.4.7, `crypt` raises `NotImplementedError` for every salt in the default rubies for glibc Linux.
