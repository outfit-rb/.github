# Licenses in a ruby

When you give someone a program with a ruby in its folder, you distribute the ruby too. It is the work of many people, under many licenses, and those licenses now apply to you. This page is about what is in a ruby, why each platform has two, and where Outfit's part ends. It isn't legal advice: read the licenses, and decide what they mean for you.

## Whose work a ruby is

Ruby itself is most of it, and Ruby has code from other projects inside, which its file `LEGAL` lists. Around it are OpenSSL, libyaml, libffi, zlib, the root certificates that Mozilla trusts, and some eighty gems. The compilers add some code to every program they make. On the Windows rubies, MSYS2's DLLs come too.

Each ruby has a list of all of it, for people in `notices/NOTICES.txt`, and for tools in `notices/sbom.spdx.json`. `NOTICES.txt` lists each component, with its version, its license, where it is in the ruby, and where its source is, and ends with the whole text of every license.

What Outfit adds is under [MIT-0](https://spdx.org/licenses/MIT-0.html), which doesn't set any conditions. A few of the patches have lines from other projects, whose notices are in the list with the rest.

## Two rubies for each platform

Licenses differ in how much they require. Most of those in a ruby, such as MIT's and Apache's, let you do as you like as long as the notices stay with the software. Others set more conditions. The LGPL requires, among other things, that the person who gets your program can replace the library with their own version of it.

Some developers will do that work for what they get in return, and others won't. You can't choose afterward, because compiled code can't be taken out of a program. So Outfit makes two rubies for every platform:

- **The default ruby** has only code that you can distribute as part of any app, through any store, with nothing more to do than leave the ruby as it is, notices included.
- **The opt-in ruby** can also have code whose license requires more of you.

The difference is meant to be one of degree. Every program and gem that runs on one runs on the other, and the opt-in ruby may only be faster or more thorough. `String#crypt` on glibc Linux is the one exception.

What the opt-in ruby brings on every platform, phones included, is [GMP](https://gmplib.org/), a library for arithmetic on large numbers. Its license is a choice of the LGPL 3 or the GPL 2, or a later version of either. Ruby has its own code for that arithmetic, and the two get the same answers, but GMP gets there sooner when an Integer has hundreds of digits or more. On an x86-64 Linux computer, it multiplied two Integers of 1,000 digits in a third of the time, and two of 100,000 digits in a sixth. A program that never works with numbers of that size gains nothing from it.

In the opt-in ruby for Windows on ARM64, GMP is compiled from its C code alone, without the assembly code that speeds it up on other platforms.

On glibc Linux, the opt-in ruby also has [libxcrypt](https://github.com/besser82/libxcrypt), under the LGPL 2.1. It is there for `String#crypt`, which Ruby leaves to a C library that it is compiled with. The default ruby for glibc Linux is compiled without one, so from Ruby 4.1.0 [the method raises an error](../reference/rubies.md#stringcrypt) in it, as in any Ruby compiled that way. The opt-in ruby for ARM64 Linux with glibc also runs on older systems, [for a reason that is itself a license](rubies-that-run-from-any-folder.md#what-a-ruby-still-needs-from-a-computer).

[Opt-in rubies](../reference/rubies.md#opt-in-rubies) lists what each one has, and where.

If you have no reason to pick, you want the default ruby. An opt-in ruby's files have `_optin` in their names, so you won't download one by accident.

## Code that brings its source

Some licenses require the source code to come with the program. A ruby with such code has the source in `notices/sources`, and its release has the same files as a separate download.

Every opt-in ruby has such a folder. For GMP and libxcrypt, it also says how Outfit built its copy, and how to put another in its place.

The Windows rubies have one too, the default ones included. Part of the code that makes Ruby work on Windows, and part of the gem `win32ole`, came from Perl, under a choice of the GPL or Perl's Artistic License. The Artistic License lets you distribute the compiled code with its source beside it, so the ruby has those few files, and the condition is met without any work of yours.

## What is yours to look after

The notices in a ruby describe the ruby as Outfit made it. They stop being complete when you add to it.

- **Your gems.** Each has a license, which its page on RubyGems.org shows. A gem with a native extension may have other projects' code compiled in.
- **Your changes.** If you change a file of the ruby, the license of that file may require you to say so.
- **The store.** An app store has terms too. Apple's, for one, require you to comply with the licenses of the open source software in your app.

Outfit checks its rubies against its rulings on each license, and a ruby with a license nobody has ruled on isn't released. The rulings, with the words of each license they rest on, are in [Licensing of Outfit's rubies](https://github.com/outfit-rb/build-tools/blob/trunk/docs/contributors/licensing.md). They are Outfit's reading, and you may read a license differently.
