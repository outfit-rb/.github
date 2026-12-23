# Patches

[outfit-rb/patches](https://github.com/outfit-rb/patches) has every change that Outfit makes to the source of Ruby and of OpenSSL, each as a patch file that `git apply` takes. A patch begins with its reason, its platforms, and its sources. [How to apply a series of patches](../how-to/apply-a-series.md) shows how to build with them, and [Changes to Ruby's source](../explanation/changes-to-rubys-source.md) explains why they exist.

## Layout

| Path | Contents |
| - | - |
| `4.1/` | the patches to Ruby 4.1, a folder for each minor version of Ruby, called a line |
| `openssl/3.5/` | the patches to OpenSSL 3.5 |
| `LINE/NAME.patch` | a patch |
| `LINE/series.yml` | for each platform, the names of its patches, in the order they apply |
| `LINE/source.yml` | the release every series of the line is proven to apply to: its URL and SHA-256 |
| `4.1/master.yml` | the commit of Ruby's master that every series of the line is proven to apply to as well, and what Ruby's source is made from at that commit |

The platforms in `series.yml` are `ios`, `android`, and RubyGems' names of the others: `arm64-darwin`, `x86_64-linux`, `aarch64-linux`, `x86_64-linux-musl`, `aarch64-linux-musl`, `x64-mingw-ucrt`, and `aarch64-mingw-ucrt`. The two architectures of a system have the same series.

Outfit's CI applies every series to both sources on each push. A workflow moves `source.yml` to Ruby's newest release of the line, and `master.yml` to master's newest commit, once a day, when every series applies to it.

## Patches to Ruby 4.1

### Compiling Ruby

| Patch | Platforms | What changes |
| - | - | - |
| [`psych-given-libyaml`](https://github.com/outfit-rb/patches/blob/trunk/4.1/psych-given-libyaml.patch) | iOS, Android | psych's `extconf.rb` takes the libyaml in the folder that `--with-libyaml-dir` gives. It first asked `pkg-config`, which in a cross build finds the building computer's. |
| [`configure-android-target-once`](https://github.com/outfit-rb/patches/blob/trunk/4.1/configure-android-target-once.patch) | Android | `configure` names Android once in `RUBY_PLATFORM`: `aarch64-linux-android`, not `aarch64-linux-android-android`. |
| [`configure-android-unversioned-libruby`](https://github.com/outfit-rb/patches/blob/trunk/4.1/configure-android-unversioned-libruby.patch) | Android | `configure` names the shared library `libruby.so`, with no version after it, since Android's package installer extracts only files named `lib*.so`. |
| [`compilers-android-tls-alias`](https://github.com/outfit-rb/patches/blob/trunk/4.1/compilers-android-tls-alias.patch) | Android | Ruby gives its thread-local variable `ruby_current_ec` no second name, which the NDK can't link for an API level below 29. |
| [`configure-macos-check-on-macos`](https://github.com/outfit-rb/patches/blob/trunk/4.1/configure-macos-check-on-macos.patch) | iOS | `configure` checks the version of macOS only when it builds for macOS, so it no longer refuses iOS. |
| [`vm-dump-without-system`](https://github.com/outfit-rb/patches/blob/trunk/4.1/vm-dump-without-system.patch) | iOS | Ruby compiles without the C library's `system()`, which it calls after a crash to run the command in `RUBY_ON_BUG`. |
| [`process-spawn-without-system`](https://github.com/outfit-rb/patches/blob/trunk/4.1/process-spawn-without-system.patch) | iOS | Ruby compiles without `system()`. Where it also has no `fork`, `Process.spawn` raises `Errno::EPERM`, and `Kernel#system` returns `nil`. |
| [`file-apple-cfstring-without-fork`](https://github.com/outfit-rb/patches/blob/trunk/4.1/file-apple-cfstring-without-fork.patch) | iOS | Ruby compiles for an Apple system without `fork`. |
| [`configure-windows-yjit`](https://github.com/outfit-rb/patches/blob/trunk/4.1/configure-windows-yjit.patch) | Windows | `configure --enable-yjit` builds [YJIT](https://github.com/ruby/ruby/blob/master/doc/jit/yjit.md) into Ruby, where it stopped with an error. Ruby's maintainers support YJIT on Windows only in builds made with Microsoft's compiler. |
| [`file-linux-types`](https://github.com/outfit-rb/patches/blob/trunk/4.1/file-linux-types.patch) | musl Linux | `file.c` compiles with musl: it includes the Linux kernel's header for `__u32` and `__u64`. The build needs those headers, which Alpine has in `linux-headers`. |

### Finding Ruby's files

| Patch | Platforms | What changes |
| - | - | - |
| [`ruby-embed-libruby-path`](https://github.com/outfit-rb/patches/blob/trunk/4.1/ruby-embed-libruby-path.patch) | iOS, Android | A program that embeds Ruby can set [`ruby_embed_libruby_path`](#ruby_embed_libruby_path). |
| [`ruby-executed-path-prefix`](https://github.com/outfit-rb/patches/blob/trunk/4.1/ruby-executed-path-prefix.patch) | Android, glibc Linux, musl Linux | When Ruby's standard library isn't beside `libruby`, a Ruby built with `--enable-load-relative` looks for it beside the path the program was started by. An Android app can so start Ruby through a link, `ROOT/bin/ruby`. |
| [`prism-embed-source-path`](https://github.com/outfit-rb/patches/blob/trunk/4.1/prism-embed-source-path.patch) | Android | A program that embeds Ruby can set [`ruby_embed_source_path`](#ruby_embed_source_path), which Prism follows. |
| [`ruby-embed-source-path`](https://github.com/outfit-rb/patches/blob/trunk/4.1/ruby-embed-source-path.patch) | Android | The reader that `--parser=parse.y` uses follows `ruby_embed_source_path` too. Apply it with `prism-embed-source-path`, which defines the variable. |
| [`ruby-windows-script-name-encoding`](https://github.com/outfit-rb/patches/blob/trunk/4.1/ruby-windows-script-name-encoding.patch) | Windows | Ruby runs a script whose path has characters that the locale's code page lacks. |
| [`ruby-windows-load-path-encoding`](https://github.com/outfit-rb/patches/blob/trunk/4.1/ruby-windows-load-path-encoding.patch) | Windows | Ruby gives each entry of `$LOAD_PATH` an encoding, so that a program can join it with a path outside ASCII. |

### Finding CA certificates

| Patch | Platforms | What changes |
| - | - | - |
| [`ruby-embed-ssl-cert-file`](https://github.com/outfit-rb/patches/blob/trunk/4.1/ruby-embed-ssl-cert-file.patch) | all | A program that embeds Ruby can set [`ruby_embed_ssl_cert_file`](#ruby_embed_ssl_cert_file). |
| [`openssl-bundled-cert-file-fallback`](https://github.com/outfit-rb/patches/blob/trunk/4.1/openssl-bundled-cert-file-fallback.patch) | Android, macOS, glibc Linux, musl Linux | `openssl.rb` sets `SSL_CERT_FILE` to `libexec/cert.pem` in Ruby's folder when the computer has no CA certificate file, and `SSL_CERT_FILE` and `SSL_CERT_DIR` are unset or empty. |
| [`openssl-bundled-cert-file`](https://github.com/outfit-rb/patches/blob/trunk/4.1/openssl-bundled-cert-file.patch) | iOS | The same, whatever files the computer has. |
| [`openssl-windows-bundled-cert-file`](https://github.com/outfit-rb/patches/blob/trunk/4.1/openssl-windows-bundled-cert-file.patch) | Windows | The same, whatever files the computer has, with `etc/ssl/cert.pem` in the folder of Ruby's standard library. |
| [`openssl-android-default-cert-file`](https://github.com/outfit-rb/patches/blob/trunk/4.1/openssl-android-default-cert-file.patch) | Android | OpenSSL reads `SSL_CERT_FILE` and `SSL_CERT_DIR` in an Android app, where it otherwise ignores the environment. |

### Running as Ruby does elsewhere

| Patch | Platforms | What changes |
| - | - | - |
| [`configure-windows-len-64-bits`](https://github.com/outfit-rb/patches/blob/trunk/4.1/configure-windows-len-64-bits.patch) | Windows | String and Array lengths (`rb_len_t`) are 64 bits, as in the Rubies that gems for Ruby 4.1 on Windows are compiled against, where `configure` leaves them at 32. An extension, or a program that embeds Ruby, compiled against a Ruby without the patch has to be compiled again. |
| [`openssl-windows-winsock-first`](https://github.com/outfit-rb/patches/blob/trunk/4.1/openssl-windows-winsock-first.patch) | Windows | The openssl extension calls Windows' socket functions, not the functions of the same names in Ruby's DLL, which made every TLS connection fail on ARM64. |
| [`file-getgroups-failure`](https://github.com/outfit-rb/patches/blob/trunk/4.1/file-getgroups-failure.patch) | iOS | `File::Stat#readable?` and its siblings answer when `getgroups` fails, as it does in the iOS Simulator, where they raised `ArgumentError`. |
| [`process-spawn-chdir-saves-copy`](https://github.com/outfit-rb/patches/blob/trunk/4.1/process-spawn-chdir-saves-copy.patch) | iOS | `Dir.pwd` works after a `Process.spawn` or `system` with `chdir:`, where it crashed a Ruby without `fork`. |
| [`setproctitle-phones`](https://github.com/outfit-rb/patches/blob/trunk/4.1/setproctitle-phones.patch) | iOS, Android | `$0 =` and `Process.setproctitle` change the name the system shows for an app's process. |
| [`umask-permission-bits`](https://github.com/outfit-rb/patches/blob/trunk/4.1/umask-permission-bits.patch) | Android | `File.umask` and the `umask:` option drop the bits beyond `0777`, for which Android ends the process. |
| [`process-android-unprivileged-ids`](https://github.com/outfit-rb/patches/blob/trunk/4.1/process-android-unprivileged-ids.patch) | Android | The methods that change user and group IDs answer as Linux does for a process without privileges, where Android ends the process. |
| [`dir-iftodt`](https://github.com/outfit-rb/patches/blob/trunk/4.1/dir-iftodt.patch) | Android | `Dir.glob` finds files under a `Dir` opened by a relative path, and reads each entry's type without a `stat`. |
| [`dir-fdsan-shared-descriptor`](https://github.com/outfit-rb/patches/blob/trunk/4.1/dir-fdsan-shared-descriptor.patch) | Android | `Dir.for_fd` can share a descriptor with another `Dir`, where Android ended the process. |
| [`process-fork-child-exit`](https://github.com/outfit-rb/patches/blob/trunk/4.1/process-fork-child-exit.patch) | Android | A child that `fork` runs a block in ends without running the app's C exit handlers, which made Android abort it. |

> [!WARNING]
> With `configure-windows-len-64-bits`, C code that passes a `long *` where Ruby's headers take an `rb_len_t *`, such as to `rb_range_beg_len`, has to pass an `rb_len_t *` instead: a `long` is 4 bytes on Windows, and Ruby writes 8. GCC 14 and later and Clang 22 and later refuse to compile such code. An earlier compiler only warns.

## Patches to OpenSSL 3.5

| Patch | Platforms | What changes |
| - | - | - |
| [`system-default-cert-paths`](https://github.com/outfit-rb/patches/blob/trunk/openssl/3.5/system-default-cert-paths.patch) | Android, macOS, glibc Linux, musl Linux | OpenSSL's default CA certificates are the first file and folder that the process can read among those where systems keep them, not a path fixed when OpenSSL was compiled. |

[CA certificates](rubies.md#ca-certificates) has the order that the patches to Ruby and OpenSSL give together.

## Variables for a program that embeds Ruby

A program that embeds a patched Ruby can set these C variables, which `libruby` exports. Declare each with `RUBY_EXTERN`, and set it before `ruby_sysinit`. Ruby reads the string where it is, so keep it in memory for as long as Ruby runs. Each is `NULL` until you set it, and Ruby then works as if it weren't patched.

### `ruby_embed_libruby_path`

<!-- SPDX-SnippetBegin
SPDX-SnippetCopyrightText: 2026 setdef
SPDX-License-Identifier: MIT-0 -->
```c
RUBY_EXTERN const char *ruby_embed_libruby_path;
```
<!-- SPDX-SnippetEnd -->

**Platforms:** iOS, Android

The path that a Ruby built with `--enable-load-relative` takes for that of its shared library, in place of the one the system gives. Ruby looks for its standard library from there: with `ROOT/lib/libruby.so`, in `ROOT/lib/ruby`.

Ruby resolves the symbolic links in the path's folder, and keeps the file's name as you gave it. So `$LOAD_PATH` and `RbConfig` name the same folders when the path leads through a link, as an Android app's files folder does: `/data/user/0/PACKAGE/files` is a link to `/data/data/PACKAGE/files`, and both use the second. If the path has no folder, or Ruby can't resolve the folder, Ruby keeps the whole path as you gave it.

The file itself doesn't have to exist.

### `ruby_embed_ssl_cert_file`

<!-- SPDX-SnippetBegin
SPDX-SnippetCopyrightText: 2026 setdef
SPDX-License-Identifier: MIT-0 -->
```c
RUBY_EXTERN const char *ruby_embed_ssl_cert_file;
```
<!-- SPDX-SnippetEnd -->

**Platforms:** all

The file of CA certificates, in PEM format, that OpenSSL trusts by default. `OpenSSL::X509::Store#set_default_paths` loads it, and `OpenSSL::X509::DEFAULT_CERT_FILE` is its path. It takes the place of the file in `SSL_CERT_FILE`, which OpenSSL then ignores, and Ruby's `ENV` doesn't have it, so the programs Ruby starts don't inherit it.

If OpenSSL can't read the file, `set_default_paths` raises nothing, and connections fail because no certificate is trusted.

### `ruby_embed_source_path`

<!-- SPDX-SnippetBegin
SPDX-SnippetCopyrightText: 2026 setdef
SPDX-License-Identifier: MIT-0 -->
```c
RUBY_EXTERN int (*ruby_embed_source_path)(const char *path, char *source, size_t size);
```
<!-- SPDX-SnippetEnd -->

**Platforms:** Android

A function that Ruby calls with the path of each Ruby file it is about to read: the main script, and the files that `load`, `require`, and `RubyVM::InstructionSequence.compile_file` read. To have Ruby read another file in its place, write that file's path to `source`, which has room for `size` bytes, 4096, and return a number other than 0. Otherwise, return 0.

The file keeps the path that Ruby asked for in `__FILE__`, `$0`, backtraces, and messages.

## Licenses

The patches are under [MIT-0](https://github.com/outfit-rb/patches/blob/trunk/LICENSES/MIT-0.txt), which doesn't set any conditions. Five have code adapted from another project, between `SPDX-SnippetBegin` and `SPDX-SnippetEnd`, and that project's license requires you to keep its copyright notice:

| Patches | Code from | License |
| - | - | - |
| `openssl-bundled-cert-file-fallback`, `openssl-bundled-cert-file`, `openssl-windows-bundled-cert-file`, `system-default-cert-paths` | [jdx/ruby](https://github.com/jdx/ruby) | BSD-2-Clause |
| `vm-dump-without-system` | [xord/cruby](https://github.com/xord/cruby) | MIT |
