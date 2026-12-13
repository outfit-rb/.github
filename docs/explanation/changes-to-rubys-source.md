# About Outfit's changes to Ruby's source

On most computers, you can build CRuby from Ruby's source as Ruby's maintainers publish it, and run it. On iOS, on Android, and on Windows with MSYS2's toolchains, you can't: a configure check refuses the target, the system ends the process at a library call it forbids, or CRuby loses the characters of a path that the console's code page can't hold. Most patches here hold the change for one such problem, and each patch's header says what goes wrong without it.

A ruby for macOS or Linux builds and runs from Ruby's source as published, and takes patches for other reasons: the CA certificates that its OpenSSL trusts, and on Linux, how CRuby finds its prefix, which [About rubies that run from any folder](rubies-that-run-from-any-folder.md#crubys-prefix-comes-from-the-path-of-its-library) describes.

## The fewest changes possible

Every change to Ruby's source is one more thing that can stop matching when Ruby's maintainers change that source. So each patch is as small a change as possible, and where CRuby's code already does the same thing elsewhere, the change follows that code: `dir-iftodt.patch` holds a definition of `IFTODT` like glibc's, and with `umask-permission-bits.patch`, CRuby keeps the permission bits of a mask that Linux keeps. Where a patch is a change to how CRuby behaves, the patched ruby behaves as CRuby does on other systems.

## For anyone who builds a ruby

The patches are plain diffs, each with its reason and its sources, under MIT-0, so anyone building a ruby on one of these platforms can read one, check its reasoning, and take it, without Outfit's build code and without owing anything. With a few of them, CRuby takes a value from the program that embeds it, such as where its library is on a phone, or which CA certificates its OpenSSL trusts, because only that program has the value. The patch for the CA certificates is in every platform's series, macOS and Linux included, since programs embed a ruby on each of them.

## A folder for each line of Ruby

Each minor version of Ruby, such as 4.1, is a separate line, so the patches for each line are in a separate folder, each proven against the release in its `source.yml`. The folder of the line that Ruby's master is of is proven against Ruby's source at a commit of master as well, which its `master.yml` holds, since Outfit builds its rubies of master with that line's patches before Ruby releases the line. A patch stays the same text for every release of its line until Ruby's maintainers move the lines in its diff.

## Changes to OpenSSL's source and to openssl.rb

Each ruby's openssl extension has OpenSSL linked into it, built from OpenSSL's source, and OpenSSL looks for the CA certificates it trusts at paths written into it when it was built, which are neither where a ruby that has moved keeps its certificates nor where every computer keeps its own. So Outfit changes OpenSSL's source as well, and keeps those changes as patches in the same repository, in `openssl/`. OpenSSL's maintainers release its versions apart from Ruby's lines, so its patches are in a folder for each line of OpenSSL, such as `openssl/3.5`, with a `source.yml` of that line's.

Every platform takes a patch to OpenSSL, and the same platform's series of Ruby's line holds a patch to `openssl.rb`, which is Ruby's source. The two go together, and which pair a platform takes depends on whose certificates its ruby trusts:

- **macOS and glibc Linux** trust the computer's certificates, as the computer's programs do. With the patch to OpenSSL, a ruby's OpenSSL looks for them where computers keep them. The patch to `openssl.rb` has a ruby fall back on the certificates it carries only on a computer that has none.
- **iOS, Android, Windows, and musl Linux** trust the certificates the ruby carries. With the patch to OpenSSL, a ruby's OpenSSL reads the file's path from the variable `PORTABLE_RUBY_SSL_CERT_FILE`, which the patch to `openssl.rb` sets before the extension loads. The variable isn't `SSL_CERT_FILE` because `openssl.rb` sets it in `ENV`, every process the ruby starts inherits `ENV`, and with `SSL_CERT_FILE` the ruby's certificates would be what every other program's OpenSSL trusts too.
- **Android** adds a patch to the extension itself, because OpenSSL ignores every environment variable in a process whose `AT_SECURE` is set, as every Android app's is.

[What a patched OpenSSL reads](../reference/patches.md#what-a-patched-openssl-reads) and [What the Android ruby's openssl extension reads](../reference/patches.md#what-the-android-rubys-openssl-extension-reads) give the paths and variables each patch uses.

## Until a release of Ruby makes it unnecessary

Outfit's maintainer drops a patch once a release of Ruby makes it unnecessary: when Ruby's maintainers fix the problem themselves, or CRuby stops doing what the patch is a workaround for. A new line of Ruby's folder holds only the patches still needed for that line.
