# About Outfit's changes to Ruby's source

On most computers, you can build CRuby from Ruby's source as Ruby's maintainers publish it, and run it. On iOS, on Android, and on Windows with MSYS2's toolchains, you can't: a configure check refuses the target, the system ends the process at a library call it forbids, or CRuby loses the characters of a path that its locale's code page can't hold (the console's code page when the process has a console, the ANSI code page when it has none). Most patches here hold the change for one such problem, and each patch's header says what goes wrong without it.

A ruby for macOS or Linux builds and runs from Ruby's source as published, and takes patches for other reasons: the CA certificates that its OpenSSL trusts, and on Linux, how CRuby finds its prefix, which [About rubies that run from any folder](rubies-that-run-from-any-folder.md#crubys-prefix-comes-from-the-path-of-its-library) describes.

## The fewest changes possible

Every change to Ruby's source is one more thing that can stop matching when Ruby's maintainers change that source. So each patch is as small a change as possible, and where CRuby's code already does the same thing elsewhere, the change follows that code: `dir-iftodt.patch` holds a definition of `IFTODT` like glibc's, and with `umask-permission-bits.patch`, CRuby keeps the permission bits of a mask that Linux keeps. Where a patch is a change to how CRuby behaves, the patched ruby behaves as CRuby does on other systems.

## For anyone who builds a ruby

The patches are plain diffs, each with its reason and its sources, under MIT-0, so anyone building a ruby on one of these platforms can read one, check its reasoning, and take it, without Outfit's build code and without owing anything. With a few of them, CRuby takes a value from the program that embeds it, such as where its library is on a phone, or which CA certificates its OpenSSL trusts, because only that program has the value. The patch for the CA certificates is in every platform's series, macOS and Linux included, since programs embed a ruby on each of them.

## A folder for each line of Ruby

Each minor version of Ruby, such as 4.1, is a separate line, so the patches for each line are in a separate folder, each proven against the release in its `source.yml`. The folder of the line that Ruby's master is of is proven against Ruby's source at a commit of master as well, which its `master.yml` holds, since Outfit builds its rubies of master with that line's patches before Ruby releases the line. A patch stays the same text for every release of its line until Ruby's maintainers move the lines in its diff.

## Changes to OpenSSL's source and to openssl.rb

Each ruby's openssl extension has OpenSSL linked into it, built from OpenSSL's source, and OpenSSL looks for the CA certificates it trusts at paths written into it when it was built, which are neither where a ruby that has moved keeps its certificates nor where every computer keeps its own. So Outfit changes OpenSSL's source as well, and keeps those changes as patches in the same repository, in `openssl/`. OpenSSL's maintainers release its versions apart from Ruby's lines, so its patches are in a folder for each line of OpenSSL, such as `openssl/3.5`, with a `source.yml` of that line's.

Every ruby trusts, by default, the file or folder in `SSL_CERT_FILE` or `SSL_CERT_DIR`, or else the computer's CA certificate file, as the computer's programs do, or else the certificates the ruby carries. Two patches carry that order on each platform:

- **A patch to OpenSSL** has it look for the computer's file where computers keep one. The iOS and Windows rubies don't take it. An app on an iPhone can't read the computer's files, and an app in the iOS Simulator reads the Mac's, so an iOS ruby that looked for them would trust in the Simulator what no iPhone trusts. Windows keeps its CA certificates in its certificate store, not in a file.
- **A patch to `openssl.rb`**, which is Ruby's source, sets `SSL_CERT_FILE` to the ruby's file before the extension loads, when neither variable is set and the computer has no CA certificate file, or on iOS and Windows whatever the computer has. The ruby's file reaches OpenSSL through the variable OpenSSL already reads, so no platform needs its OpenSSL to read another, and a file that a program names in `SSL_CERT_FILE` after `require "openssl"` still comes first.
- **Android** adds a patch to the extension itself, because OpenSSL ignores every environment variable in a process whose `AT_SECURE` is set, as every Android app's is.

[Where a patched ruby's OpenSSL finds CA certificates](../reference/patches.md#where-a-patched-rubys-openssl-finds-ca-certificates) and [What the Android ruby's openssl extension reads](../reference/patches.md#what-the-android-rubys-openssl-extension-reads) give the paths and variables each patch uses.

## Until a release of Ruby makes it unnecessary

Outfit's maintainer drops a patch once a release of Ruby makes it unnecessary: when Ruby's maintainers fix the problem themselves, or CRuby stops doing what the patch is a workaround for. A new line of Ruby's folder holds only the patches still needed for that line.
