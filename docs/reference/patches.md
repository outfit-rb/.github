# Outfit's patches

## A line of Ruby's folder

A line of Ruby is every release of one major and minor version of Ruby, such as 4.1.0-preview2, 4.1.0, and 4.1.1 for the 4.1 line; Ruby's maintainers call it a branch or a release series. In [outfit-rb/patches](https://github.com/outfit-rb/patches), each folder named for a line of Ruby, such as `4.1`, holds:

| File | What it is |
| - | - |
| `NAME.patch` | one change to Ruby's source: a header, then a diff that `git apply` applies |
| `series.yml` | for each platform, the names of its patches, in the order to apply them |
| `source.yml` | the Ruby source the folder's patches are for: its `url`, its `sha256`, and its `revision` |

Platforms are named as RubyGems names them, such as `x64-mingw-ucrt`, and `ios` and `android` for the phones.

## A patch's header

Every patch begins with a header, then a line `---`, then its diff:

| Part | What it holds |
| - | - |
| `Subject:` line | the change, in one line |
| paragraphs | what goes wrong without the patch, and what the change is |
| `Platforms:` line | the platforms the patch is for, separated by commas |
| `Sources:` list | the source code, documentation, and files that show why, each with its version or line |

## Which patches are for which platform

A folder's `series.yml` lists each platform's patches, and each patch's `Platforms:` line lists the platforms the patch is for. The two always agree.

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
- **Default:** `NULL`, with which CRuby takes the path of the file that holds its library, as unpatched CRuby does.
- **When to set it:** before CRuby starts, before `ruby_init`. Keep the string valid while CRuby runs.
- **What CRuby does with it:** in a ruby built with `--enable-load-relative`, CRuby takes its prefix, and from it `RbConfig`, `$LOAD_PATH`, and where `gem` installs, from this path as it would from its library's. Give the path of the library file under the ruby's root, such as `ROOT/lib/libruby.so`. CRuby built without `--enable-load-relative` doesn't read it.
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
- **The environment:** OpenSSL takes this file whatever `SSL_CERT_FILE` or `PORTABLE_RUBY_SSL_CERT_FILE` holds, and CRuby puts nothing in `ENV` for it. OpenSSL still looks in its default certificate folder too, `OpenSSL::X509::DEFAULT_CERT_DIR`, or the folder in `SSL_CERT_DIR`.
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

## What the Android ruby's openssl extension reads

### `PORTABLE_RUBY_SSL_CERT_FILE`

An environment variable: the CA certificate file the openssl extension's OpenSSL trusts by default on Android, where OpenSSL itself reads no environment variable in an app.

- **Platforms:** `android`.
- **When it's read:** each time OpenSSL asks for its default certificate file, such as when an `OpenSSL::X509::Store` sets its default paths, and once when CRuby loads the extension, for `OpenSSL::X509::DEFAULT_CERT_FILE`.
- **Set and not empty:** OpenSSL takes the file at that path.
- **Unset or empty:** OpenSSL takes the default file compiled into it.
- **Who sets it:** in Outfit's rubies, `openssl.rb`, before CRuby loads the extension, to `SSL_CERT_FILE` or to the `libexec/cert.pem` beside the ruby. Every child process inherits it, as with any environment variable.
- **A program that embeds the ruby** names its CA certificate file with [`ruby_embed_ssl_cert_file`](#ruby_embed_ssl_cert_file) instead, which OpenSSL takes whatever the environment holds.
