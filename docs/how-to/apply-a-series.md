# How to apply a platform's patches to Ruby's source

In this guide you patch a tree of Ruby's source for one platform, before you configure and build it. You need git, and the source of the CRuby you're about to build.

## Find the platform's series

In [outfit-rb/patches](https://github.com/outfit-rb/patches), open the folder for the line of Ruby you build, such as `4.1` for Ruby 4.1, and its `series.yml`. Under your platform's name it lists the patches, in the order to apply them. For x64 Windows:

```yaml
x64-mingw-ucrt:
  - ruby-windows-script-name-encoding
  - ruby-windows-load-path-encoding
  - openssl-windows-winsock-first
  - ruby-embed-ssl-cert-file
```

Each name is a file in the folder with `.patch` added. CRuby doesn't need any patches for a platform that isn't in `series.yml`.

## Apply each patch, in order

In the tree of Ruby's source, run `git apply` on each patch of the list, in order:

```console
$ cd ruby-4.1.0-preview2
$ git apply -v ../patches/4.1/ruby-windows-script-name-encoding.patch
Checking patch ruby.c...
Applied patch ruby.c cleanly.
$ git apply -v ../patches/4.1/ruby-windows-load-path-encoding.patch
Checking patch ruby.c...
Applied patch ruby.c cleanly.
$ git apply -v ../patches/4.1/openssl-windows-winsock-first.patch
Checking patch ext/openssl/extconf.rb...
Applied patch ext/openssl/extconf.rb cleanly.
$ git apply -v ../patches/4.1/ruby-embed-ssl-cert-file.patch
Checking patch ruby.c...
Checking patch ext/openssl/ossl_x509.h...
Checking patch ext/openssl/ossl_x509.c...
Checking patch ext/openssl/ossl_x509store.c...
Applied patch ruby.c cleanly.
Applied patch ext/openssl/ossl_x509.h cleanly.
Applied patch ext/openssl/ossl_x509.c cleanly.
Applied patch ext/openssl/ossl_x509store.c cleanly.
```

The tree doesn't have to be a git repository. Then configure and build CRuby as you would without the patches.

## When git can't apply a patch

`git apply` applies a patch whole or not at all. When it can't apply one, it changes nothing, exits with status 1, and prints the file and line it couldn't match:

```console
$ git apply -v ../patches/4.1/openssl-windows-winsock-first.patch
Checking patch ext/openssl/extconf.rb...
error: while searching for:
append_ldflags(extldflags.split) if extldflags
...
error: patch failed: ext/openssl/extconf.rb:202
error: ext/openssl/extconf.rb: patch does not apply
```

That happens when the patch is already applied, as in that example, or when the lines it changes differ in your source. Check your source against the folder's `source.yml`, which holds the URL and SHA-256 of the Ruby release that the folder's patches are for. When you build Ruby's master, check your source's revision against the `master.yml` in the folder of master's line, which gives the revision of the day's snapshot of master that the patches are for: [Which Ruby sources a line's series apply to](../reference/patches.md#which-ruby-sources-a-lines-series-apply-to) says how far behind master that day can be.

## From a build tool written in Ruby

`Series`, in `lib/series.rb`, reads a folder's `series.yml` and applies a platform's patches the same way, stopping at the first it can't apply:

<!-- SPDX-SnippetBegin -->
<!-- SPDX-License-Identifier: MIT-0 -->
<!-- SPDX-SnippetCopyrightText: 2026 setdef -->
```ruby
require_relative "patches/lib/series"

Series.load("patches/4.1", "android").apply("ruby-4.1.0-preview2")
```
<!-- SPDX-SnippetEnd -->

`Series.load` raises `Series::Failure` for a platform with no series, and `#apply` raises it, with git's message, for a patch git can't apply, leaving the ones before it applied. [`sig/series.rbs`](https://github.com/outfit-rb/patches/blob/trunk/sig/series.rbs) holds each method's documentation.
