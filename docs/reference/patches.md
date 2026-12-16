# Outfit's patches

## A line of Ruby's folder

A line of Ruby is every release of one major and minor version of Ruby, such as 4.1.0-preview2, 4.1.0, and 4.1.1 for the 4.1 line; Ruby's maintainers call it a branch or a release series. In [outfit-rb/patches](https://github.com/outfit-rb/patches), each folder named for a line of Ruby, such as `4.1`, holds:

| File | What it is |
| - | - |
| `NAME.patch` | one change to Ruby's source: a header, then a diff that `git apply` applies |
| `series.yml` | for each platform, the names of its patches, in the order to apply them |
| `source.yml` | the release of Ruby the folder's patches are for: its `url`, its `sha256`, and its `revision` |
| `master.yml` | only in the folder of the line that Ruby's master is of: the record of a commit of Ruby's master that the folder's patches are for too. It holds the commit's whole hash as `revision`, the `date` of the commit, master's `version` at it, the container `image` whose tools make Ruby's source from the commit, the `sha256` of the commit's files, and the `sha256` of each bundled gem in `gems`. |

Platforms are named as RubyGems names them, such as `x64-mingw-ucrt`, and `ios` and `android` for the phones.

## A line of OpenSSL's folder

A line of OpenSSL is every release of one major and minor version of OpenSSL, such as 3.5.10 and 3.5.11 for the 3.5 line. Outfit's rubies link OpenSSL into their openssl extension, built from OpenSSL's source with Outfit's patches. In outfit-rb/patches, the folder `openssl` holds a folder for each line of OpenSSL, such as `openssl/3.5`, laid out as a line of Ruby's folder is:

| File | What it is |
| - | - |
| `NAME.patch` | one change to OpenSSL's source: a header, then a diff that `git apply` applies |
| `series.yml` | for each platform, the names of its patches, in the order to apply them |
| `source.yml` | the release of OpenSSL the folder's patches are for: its `version`, its `url`, and its `sha256` |

Every series of a line of OpenSSL's folder applies, with `git apply`, to the release in the folder's `source.yml`. A series may apply to other releases of its line, but nothing checks that it does.

## Which Ruby sources a line's series apply to

Every series of a line's folder applies, with `git apply`, to the release in the folder's `source.yml`, and, in the folder of the line that Ruby's master is of, to Ruby's source at the commit of master that its `master.yml` holds. For example, while master's version is 4.1.0-dev, the `4.1` folder holds `master.yml`, and each of its series applies to Ruby 4.1.0-preview2 and to Ruby's master at the commit in `4.1/master.yml`. A series may apply to other releases of its line, and to master at other commits, but nothing checks that it does.

Ruby's repository holds no `configure`, which some patches change, so the source that a series applies to for master is made from the commit as Ruby makes its snapshots, with Ruby's `tool/make-snapshot`. `master.yml` holds a SHA-256 or a digest for everything that source is made from, so anyone can make the same source on any later day, and nothing depends on a tarball that Ruby serves for a day. From a checkout of [outfit-rb/build-tools](https://github.com/outfit-rb/build-tools) at the commit that `.github/workflows/ci.yml` in outfit-rb/patches calls its `source.yml` at, with docker or podman installed, run:

```console
$ .github/scripts/ruby-source.sh make ../patches/4.1/master.yml ../ruby-master
```

It writes `ruby-master/ruby-source.tar.gz`, a gzip tarball shaped as a release's.

Each day, once every series applies to Ruby's source at master's newest commit, Outfit's automation moves `master.yml` to that commit, and into the next line's folder once master's version is of that line. When a series doesn't apply, `master.yml` stays at the newest commit every series applies to, until a change to the series lets the record move, so a `date` of several days ago can mean that some series doesn't apply to master as it is now. Compare the record's `revision` with your source's.

## A patch's header

Every patch, Ruby's and OpenSSL's, begins with a header, then a line `---`, then its diff:

| Part | What it holds |
| - | - |
| `Subject:` line | the change, in one line |
| paragraphs | what goes wrong without the patch, and what the change is |
| `Platforms:` line | the platforms the patch is for, separated by commas |
| `Sources:` list | the source code, documentation, and files that show why, each with its version or line |

A patch that holds another project's code under that project's license also has `SPDX-SnippetBegin` and its `SPDX-` lines after its `Sources:` list, and `SPDX-SnippetEnd` after its diff. `git apply` reads neither.

## Which patches are for which platform

A folder's `series.yml` lists each platform's patches, and each patch's `Platforms:` line lists the platforms the patch is for. The two always agree.

The patches to `openssl.rb` in a line of Ruby's series tell OpenSSL where a ruby's CA certificates are, for the OpenSSL that the same platform's series in `openssl/` patches. Apply a platform's series of Ruby's line and of OpenSSL's line together.

## What a program that embeds a patched ruby sets

A program that embeds a ruby built with these patches can set three variables that a ruby built without them doesn't have.

### `ruby_embed_libruby_path`

<!-- SPDX-SnippetBegin -->
<!-- SPDX-License-Identifier: MIT-0 -->
<!-- SPDX-SnippetCopyrightText: 2026 setdef -->
```c
extern const char *ruby_embed_libruby_path;
```
<!-- SPDX-SnippetEnd -->

The path CRuby takes its prefix from, in place of the path of the file that holds CRuby's library, `libruby`.

- **Platforms:** `ios`, `android`.
- **Default:** `NULL`.
- **When it is `NULL`:** CRuby takes the path of the file that holds `libruby`, as unpatched CRuby does. On `ios`, `arm64-darwin`, `x64-mingw-ucrt`, and `aarch64-mingw-ucrt`, it keeps that path's prefix. On `android`, `x86_64-linux`, `aarch64-linux`, `x86_64-linux-musl`, and `aarch64-linux-musl`, CRuby also checks that the prefix holds at least one of its library folders, those of `ruby_initial_load_paths` in its source. When the prefix holds none, as when an Android app's program and `libruby` sit in the folder of native libraries, apart from the ruby's `lib/ruby`, CRuby takes its prefix from the first of these paths whose prefix holds one:
  1. `AT_EXECFN`, the path the program was executed by, which a search of `PATH` has made whole. For a `#!` script, it is the script's path.
  2. `argv[0]`. For a `#!` script, it is the path of the script's interpreter.

  A path counts only while it leads to the file that is running, the file `/proc/self/exe` leads to. CRuby tries it with its folder's real path, so `./ruby` run inside `ROOT/bin` is `ROOT/bin/ruby`, and then through each link it leads through, one at a time, so a link in another folder leads on to `ROOT/bin/ruby`. A relative path leads from the folder the program started in, whatever `-C` or `-x` change later. CRuby takes the prefix of such a path as it does from `libruby`'s: `ROOT/bin/ruby` gives `ROOT`. When neither path gives a prefix that holds a library folder, CRuby keeps `libruby`'s. In a process that runs with `AT_SECURE` set, such as a set-user-ID program, CRuby takes neither path, since whoever starts a program chooses both. The Linux platforms have no `ruby_embed_libruby_path` to set, so their rubies always take the prefix this way. When a program sets the variable, CRuby takes that path whatever the program was started by.
- **When to set it:** before CRuby starts, before `ruby_init`. Keep the string valid while CRuby runs.
- **What CRuby does with it:** in a ruby built with `--enable-load-relative`, CRuby takes its prefix, and from it `RbConfig`, `$LOAD_PATH`, and where `gem` installs, from this path as it would from its library's. Give the path of the library file under the ruby's root, such as `ROOT/lib/libruby.so`. CRuby resolves the links in the path's folder, as it does in the path of its library, so a folder that a link leads to, such as an Android app's files folder `/data/user/0/PACKAGE/files`, a link to `/data/data/PACKAGE/files`, gives the same `$LOAD_PATH` and `RbConfig` as its real path. CRuby keeps the file's name as you gave it, since on Android the file is a link to the app's native libraries, and keeps a path whose folder it can't resolve as you gave it. CRuby built without `--enable-load-relative` doesn't read it.
- **Defined in:** libruby, and exported from a shared libruby.

### `ruby_embed_source_path`

<!-- SPDX-SnippetBegin -->
<!-- SPDX-License-Identifier: MIT-0 -->
<!-- SPDX-SnippetCopyrightText: 2026 setdef -->
```c
extern int (*ruby_embed_source_path)(const char *path, char *buffer, size_t size);
```
<!-- SPDX-SnippetEnd -->

A function CRuby calls for each Ruby file it reads by path, which may give CRuby another file to read in its place.

- **Platforms:** `android`.
- **Default:** `NULL`, with which CRuby reads each file at its path.
- **When CRuby calls it:** each time it reads a Ruby file by its path: the main script, `load`, `require`, `RubyVM::InstructionSequence.compile_file`, and, with `--parser=parse.y`, every file that parser reads.
- **What the function does:** to have CRuby read another file, write that file's path into `buffer`, NUL-terminated and at most `size` bytes with the NUL, and return nonzero. To have CRuby read the file at `path`, return 0.
- **What stays the same:** `path` stays the file's name in `__FILE__`, `$0`, backtraces, and messages, whichever file CRuby reads.
- **Defined in:** libruby, and exported from a shared libruby.

### `ruby_embed_ssl_cert_file`

<!-- SPDX-SnippetBegin -->
<!-- SPDX-License-Identifier: MIT-0 -->
<!-- SPDX-SnippetCopyrightText: 2026 setdef -->
```c
RUBY_EXTERN const char *ruby_embed_ssl_cert_file;
```
<!-- SPDX-SnippetEnd -->

The CA certificate file that the openssl extension's OpenSSL trusts by default, in place of OpenSSL's default certificate file.

- **Platforms:** every platform with a series: `ios`, `android`, `arm64-darwin`, `x86_64-linux`, `aarch64-linux`, `x86_64-linux-musl`, `aarch64-linux-musl`, `x64-mingw-ucrt`, and `aarch64-mingw-ucrt`.
- **Default:** `NULL`, with which OpenSSL takes its default certificate file, as with unpatched CRuby.
- **When to set it:** before CRuby starts, before `ruby_init`. Keep the string valid while CRuby runs, and don't change it.
- **What CRuby does with it:** `OpenSSL::X509::Store#set_default_paths` loads the certificates in this file in place of OpenSSL's default certificate file, and `OpenSSL::X509::DEFAULT_CERT_FILE` is this path. So OpenSSL trusts them for every connection that verifies against the default store, such as those of `Net::HTTP` and RubyGems, and those of an `OpenSSL::SSL::SSLContext` whose `set_params` is given no `ca_file`, `ca_path`, or `cert_store`.
- **The environment:** OpenSSL takes this file whatever `SSL_CERT_FILE` holds, and CRuby puts nothing in `ENV` for it. OpenSSL still looks in its default certificate folder too, `OpenSSL::X509::DEFAULT_CERT_DIR`, or the folder in `SSL_CERT_DIR`.
- **A file OpenSSL can't read:** the store gets no certificates from it, and `set_default_paths` raises nothing, as with OpenSSL's default file. Connections that verify against the default store then fail.
- **Read by:** the openssl extension in CRuby's source. A newer version of the openssl gem, installed in its place, doesn't read it.
- **Defined in:** libruby, and exported from a shared libruby. `RUBY_EXTERN`, from `ruby.h`, is `extern`, and on Windows `extern __declspec(dllimport)`, as a variable that a program takes from a DLL needs. A program that loads libruby when it runs, rather than linking it, sets the variable through the address that `dlsym` gives for its name, or `GetProcAddress` on Windows.

To honor `SSL_CERT_FILE`, as a ruby's `bin/ruby` does, name the file in `SSL_CERT_FILE` when it is set and not empty, and the file the program ships otherwise:

<!-- SPDX-SnippetBegin -->
<!-- SPDX-License-Identifier: MIT-0 -->
<!-- SPDX-SnippetCopyrightText: 2026 setdef -->
```c
#include <ruby.h>
#include <stdlib.h>

RUBY_EXTERN const char *ruby_embed_ssl_cert_file;

/* Before ruby_init: bundle is the path of the CA file the program ships. */
static void
name_ca_file(const char *bundle)
{
    const char *named = getenv("SSL_CERT_FILE");

    ruby_embed_ssl_cert_file = named != NULL && named[0] != '\0' ? named : bundle;
}
```
<!-- SPDX-SnippetEnd -->

## Where a patched ruby's OpenSSL finds CA certificates

A ruby built with these patches trusts by default the CA certificates of the first of these that it finds, on every platform:

1. The file in `SSL_CERT_FILE`, or the folder in `SSL_CERT_DIR`, when either is set and not empty.
2. The computer's CA certificate file: the first of these that the process can read, on every platform but `ios`, `x64-mingw-ucrt`, and `aarch64-mingw-ucrt`:
   1. `/etc/ssl/certs/ca-certificates.crt`
   2. `/etc/pki/tls/certs/ca-bundle.crt`
   3. `/etc/ssl/ca-bundle.pem`
   4. `/etc/ssl/cert.pem`
3. The ruby's own file: `libexec/cert.pem`, two folders above the ruby's `bin/ruby`, or on Windows `etc/ssl/cert.pem` in Ruby's library folder, `RbConfig::CONFIG["rubylibdir"]`.

A program that embeds the ruby and sets [`ruby_embed_ssl_cert_file`](#ruby_embed_ssl_cert_file) has OpenSSL take that file in place of all three.

### The computer's file

With `openssl/3.5/system-default-cert-paths.patch`, each time a program asks, OpenSSL's default CA certificate file is the first of the four files that the process can read, and the file compiled into it when it can read none. Its default folder is the first of `/etc/ssl/certs` and `/etc/pki/tls/certs` that the process can read, and the folder compiled into it when it can read neither. `SSL_CERT_FILE` and `SSL_CERT_DIR` still name a file and a folder in their place.

- **Platforms:** `arm64-darwin`, `x86_64-linux`, `aarch64-linux`, `x86_64-linux-musl`, `aarch64-linux-musl`, and `android`.
- **On iOS:** OpenSSL isn't patched. An app on an iPhone can't read the computer's files, and an app in the iOS Simulator reads the Mac's, so the iOS ruby looks at none of them, in the Simulator too.
- **On Windows:** OpenSSL isn't patched. Windows keeps its CA certificates in its certificate store, not in any of the four files.

### The ruby's own file

Before CRuby loads the openssl extension, `openssl.rb` sets `SSL_CERT_FILE` to the ruby's own file when that file exists, `SSL_CERT_FILE` and `SSL_CERT_DIR` are each unset or empty, and, on a platform that looks at the computer's files, the computer has none of the four:

| Platforms | Patch |
| - | - |
| `arm64-darwin`, `x86_64-linux`, `aarch64-linux`, `x86_64-linux-musl`, `aarch64-linux-musl`, `android` | `4.1/openssl-bundled-cert-file-fallback.patch` |
| `ios` | `4.1/openssl-bundled-cert-file.patch` |
| `x64-mingw-ucrt`, `aarch64-mingw-ucrt` | `4.1/openssl-windows-bundled-cert-file.patch` |

So wherever a ruby trusts its own file, `ENV["SSL_CERT_FILE"]` holds that file's path after `require "openssl"`, and every process the ruby starts inherits it, as with any environment variable. `openssl.rb` sets the same in a program that embeds the ruby as in the ruby's `bin/ruby`, whatever file `ruby_embed_ssl_cert_file` holds.

## What the Android ruby's openssl extension reads

OpenSSL ignores every environment variable in a process whose `AT_SECURE` is set, as every Android app's is. With `4.1/openssl-android-default-cert-file.patch`, the Android ruby's openssl extension reads `SSL_CERT_FILE` and `SSL_CERT_DIR` itself, and has OpenSSL take the file and the folder they hold, so that they come first in an app, as on every other platform.

- **Platforms:** `android`.
- **When they're read:** each time OpenSSL asks for its default certificate file or folder, such as when an `OpenSSL::X509::Store` sets its default paths, and once when CRuby loads the extension, for `OpenSSL::X509::DEFAULT_CERT_FILE` and `OpenSSL::X509::DEFAULT_CERT_DIR`.
- **Set and not empty:** OpenSSL takes the file or the folder at that path.
- **Unset or empty:** OpenSSL takes its default file or folder, as `system-default-cert-paths.patch` makes it.
