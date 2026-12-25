# How to apply a series of patches

This guide shows you how to build Ruby yourself, on macOS or Linux, with the changes Outfit makes for a platform. You apply the platform's series, which is a list of patches in order, to Ruby's source. If you compile OpenSSL too, it has a separate series.

You need git, and [what Ruby's build needs](https://docs.ruby-lang.org/en/master/contributing/building_ruby_md.html). [Patches](../reference/patches.md) says what each patch changes. If you want one patch and not the series, `git apply` takes it alone, unless its entry there says otherwise.

## Get the patches, and the source they fit

1. Clone the patches:

   ```sh
   git clone https://github.com/outfit-rb/patches
   ```

2. Download the release of Ruby that they fit, whose URL and SHA-256 are in `source.yml`, and check it:

   <details>
   <summary>macOS</summary>

   ```console
   % url=$(sed -n 's/^url: //p' patches/4.1/source.yml)
   % sum=$(sed -n 's/^sha256: //p' patches/4.1/source.yml)
   % curl -LO "$url"
   % echo "$sum  ${url##*/}" | shasum -a 256 -c
   ```

   </details>

   <details>
   <summary>Linux</summary>

   ```console
   $ url=$(sed -n 's/^url: //p' patches/4.1/source.yml)
   $ sum=$(sed -n 's/^sha256: //p' patches/4.1/source.yml)
   $ curl -LO "$url"
   $ echo "$sum  ${url##*/}" | sha256sum -c
   ```

   </details>

   The last command prints the file's name, then `OK`. If it prints `FAILED` instead, delete the file and download it again.

3. Unpack it beside `patches`, and go into its folder:

   ```sh
   tar -xzf "${url##*/}"
   cd ruby-4.1*/
   ```

## Apply the series

Set `platform` to one of the names in `patches/4.1/series.yml`, such as `arm64-darwin` for macOS or `x86_64-linux` for glibc Linux. Then read its patches from the file, and apply each, stopping at the first that doesn't apply:

<!-- SPDX-SnippetBegin
SPDX-SnippetCopyrightText: 2026 setdef
SPDX-License-Identifier: MIT-0 -->
```sh
platform=x86_64-linux
awk -v p="$platform:" '/^[^ #]/ { on = ($1 == p) } on && /^ / { print $2 }' ../patches/4.1/series.yml |
  while read -r name; do
    git apply -v "../patches/4.1/$name.patch" || break
  done
```
<!-- SPDX-SnippetEnd -->

For each file it changes, git prints a line that ends in `cleanly.`:

```text
Checking patch ruby.c...
Checking patch ext/openssl/ossl_x509.h...
Checking patch ext/openssl/ossl_x509.c...
Checking patch ext/openssl/ossl_x509store.c...
Applied patch ruby.c cleanly.
Applied patch ext/openssl/ossl_x509.h cleanly.
Applied patch ext/openssl/ossl_x509.c cleanly.
Applied patch ext/openssl/ossl_x509store.c cleanly.
Checking patch ext/openssl/lib/openssl.rb...
Applied patch ext/openssl/lib/openssl.rb cleanly.
Checking patch ruby.c...
Applied patch ruby.c cleanly.
```

If it prints nothing, `platform` isn't a name in `series.yml`.

## Compile Ruby

Configure and compile Ruby as you otherwise would. Some patches do nothing without something from you:

- `ruby-embed-libruby-path` and `ruby-executed-path-prefix` work in a Ruby configured with `--enable-load-relative`.
- `openssl-bundled-cert-file` and `openssl-bundled-cert-file-fallback` point OpenSSL to a file that Ruby's build doesn't make. After `make install`, put your CA certificates, in PEM format, in `libexec/cert.pem` under Ruby's prefix. For `openssl-windows-bundled-cert-file`, the file is `etc/ssl/cert.pem` in the folder of the standard library.
- `configure-windows-yjit` works when you give `configure` the option `--enable-yjit`. Install Rust for `x86_64-pc-windows-gnu`, or on ARM64 for `aarch64-pc-windows-gnullvm`, and put its `bin` folder on `PATH` after your C compiler's. Ahead of it, Rust's DLLs can take the place of GCC's own, and GCC then stops without a message.

## Apply the series to OpenSSL

If your Ruby will move between computers and you compile OpenSSL into it, patch OpenSSL first, so that it looks for certificates on each computer. The series for macOS, Linux, and Android has one patch. iOS and Windows have none.

Download the source in `patches/openssl/3.5/source.yml` as you did Ruby's, and in its folder, run:

```sh
git apply ../patches/openssl/3.5/system-default-cert-paths.patch
```

## When a patch doesn't apply

`git apply` names the file and line that didn't match, and changes nothing. The source isn't the one the patch fits:

- **An earlier release of the same minor version:** use the patches from when that release was the newest. In `patches`, `git log 4.1/source.yml` lists the commits that moved from one release to the next.
- **Ruby's master:** `patches/4.1/master.yml` has the commit that the patches fit, as `revision`. A clone of Ruby's repository has no `configure`, which some of the patches for iOS and Android change, so run `./autogen.sh` first.
- **A source with changes of yours:** apply Outfit's patches first.
