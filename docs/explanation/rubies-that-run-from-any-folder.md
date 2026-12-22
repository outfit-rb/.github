# Rubies that run from any folder

You can unpack one of Outfit's rubies anywhere, move it, rename its folder, or copy it to another computer, and it keeps working, gems and all. Most Rubies don't allow that. This page is about what holds them in place, and what lets these go.

## What holds a Ruby in place

A Ruby usually ends its life in the folder it was compiled for. When you compile Ruby, you give `configure` a prefix, such as `/usr/local`, and that path goes into the program. When the program starts, it looks for its standard library there. Move the folder, and Ruby can't find `rubygems.rb`.

The prefix is only the first of several ties. The program needs a shared library, and the system has to find it. The extensions need OpenSSL, libyaml, and other libraries, which another computer may not have, or may have in other folders. OpenSSL has another path compiled in, where it looks for the certificates it should trust. And the commands of gems, such as `rake`, begin with a line that names the Ruby to run them by its full path.

A version manager lives with all of this by compiling Ruby on each computer, in the folder where it will stay. That works for a developer. It doesn't work for a person who only wants to run your program, and who has no compiler.

## What lets a ruby move

Outfit unties them one at a time.

**Ruby finds its library from where it is.** Ruby's `configure` has an option for this, `--enable-load-relative`. A Ruby built with it asks the system which file its shared library was loaded from, and works out its prefix from the answer. RubyGems follows suit: the commands it writes for such a Ruby look for the `ruby` beside them.

**The program finds its shared library beside it.** macOS and Linux let a program say where its libraries are, relative to itself, and Windows looks in the program's folder first. So `bin/ruby` finds `libruby` in the ruby's folder even on a computer that has another one.

**The libraries come too.** OpenSSL, libyaml, libffi, and zlib are compiled into the extensions that use them. This costs some megabytes, and it means that a fix to OpenSSL reaches you in a new ruby, not from your system's package manager. In exchange, a ruby works on a computer with a different OpenSSL, or none.

**Certificates come from the computer first.** A ruby can't know where the next computer keeps the certificates it trusts, so OpenSSL is patched to look in the places where systems keep them. The computer's own come first because its owner looks after them: a company may have added its own authority, and the system updates the list. The ruby has a list too, for a computer without one. Windows and iOS keep theirs where OpenSSL can't read files, so there the ruby's list is the only one. [CA certificates](../reference/rubies.md#ca-certificates) has the exact order.

**Gems can still be compiled.** A ruby has Ruby's headers, and the headers and static libraries of OpenSSL and libyaml, so a native extension that needs those compiles against the ruby and not against the computer. The compiled gem goes in the ruby's folder, and moves with it.

## What a ruby still needs from a computer

One library can't come too: the system's own. Programs reach the operating system through it, and a program compiled against a version of it runs with that version or a later one, never an earlier. So each ruby has an oldest system it runs on. On Linux, that is decided by the version of glibc it was compiled against, and Outfit compiles against an old one, 2.28 from 2018, to reach most computers in use.

ARM64 is the exception. The default ruby there needs glibc 2.39, and the reason is a license, not a feature. A few lines of glibc that start a program are copied into every program compiled against it. For ARM64, versions before 2.37 lack the statement that lets you distribute that copy freely, so a program compiled against them passes on the conditions of the LGPL. Outfit chose the later glibc for the default ruby, and offers the earlier one in the [opt-in ruby](licenses-in-a-ruby.md#two-rubies-for-each-platform).

musl, the C library of Alpine Linux, is a different library with the same purpose, and a program compiled for one can't run on the other. It has rubies of its own.

## Where a folder isn't enough

A phone doesn't run programs from folders. An app is a sealed package, the system decides where its parts go, and an iPhone won't start a second program at all. So on a phone, Ruby is a library that your app loads. The same question, "where am I?", gets a stranger answer: the system puts Ruby's shared library in one place, and your app keeps Ruby's `.rb` files in another. The library can't work out one from the other, so your app tells it, with [a variable that Outfit's patches add](../reference/patches.md#variables-for-a-program-that-embeds-ruby).

## What can still tie a ruby down

A ruby moves as long as what you add to it does. A gem's extension may be compiled against a library of your computer's, such as `libpq` for `pg`, and it then needs that library wherever it goes. Your program may look for a path that exists only on your computer. The surest check is to run the folder on a computer that has never had Ruby.

One executable file would be tidier to hand over than a folder, and projects such as [tebako](https://github.com/tamatebako/tebako) make one. A folder has advantages too: it is a plain copy of what Ruby expects, you can look inside, and an installer, a Mac app, or a zip can hold it.
