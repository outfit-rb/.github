# Changes to Ruby's source

Outfit builds CRuby from the source that Ruby's maintainers publish, and on every platform it first changes a few lines. This page is about why it changes any, how it decides which, and what kinds of change there are. [Patches](../reference/patches.md) lists every one.

## Why change anything

Ruby's maintainers write for the places where Ruby usually runs: a server or a developer's computer, with Ruby compiled for the folder it is in. Outfit's rubies go elsewhere. They run from any folder, on phones, inside other programs, and on Windows computers whose owners have never seen a console. In those places, some of Ruby doesn't compile, and some of it compiles and does the wrong thing.

A change has a cost. It is one more thing that can break when Ruby's source moves, and one more way in which your ruby isn't the Ruby that others test. So Outfit changes as little as it can, and prefers any way that leaves Ruby's source alone. Where a program that embeds Ruby can do something itself, such as set a locale or a home folder, no patch does it. Where an option of `configure` is enough, no patch replaces it. A patch is for what is left. When a release of Ruby makes one unnecessary, Outfit drops it.

Each patch is also written so that anyone who builds Ruby for that platform could use it, whether or not they use anything else of Outfit's. That is why the patches are files in a repository of their own, and not steps in Outfit's build.

## Five kinds of change

### Ruby doesn't compile there

iOS has no `system()` function, and an iPhone won't let an app start a process, so the parts of Ruby that do either have to compile without them. musl's headers leave out two types that one file of Ruby's uses. Android's build tools want the shared library named without a version. Most of these patches change a line or two.

### Ruby can't find its files

A Ruby in a folder works out where its files are from the location of its shared library. A phone breaks that link, because the system keeps an app's libraries apart from its other files. No option can put it back, since only the app knows where it put them. So the patches add variables that the app sets before Ruby starts.

Windows has the same problem in another form. Ruby reads its command line in UTF-8, then converts the script's name to the encoding of its locale. That is the code page of the console, or, for a program with no console, the system's ANSI code page. A code page can hold only some of the world's characters. Ruby put a `?` in place of each one it couldn't, and then looked for a script by that name. So a program in a folder named for a person called Zoë or 京子 could fail to start on one computer and not on another. The patches keep the name in UTF-8 when the code page can't hold it.

### OpenSSL can't find its certificates

This is the one change that every platform has. Two of the usual assumptions fail at once: that OpenSSL will be used where it was compiled, and that its certificates are in the folder it was told then. [Rubies that run from any folder](rubies-that-run-from-any-folder.md#what-lets-a-ruby-move) tells that story. The code that looks for the computer's certificates comes from [jdx/ruby](https://github.com/jdx/ruby), whose rubies move too.

One more patch is for programs that embed Ruby. Such a program could already name its certificates in the environment, in `SSL_CERT_FILE`. But then Ruby code finds the variable in `ENV`, and every program that Ruby starts inherits it. The patch adds a C variable that does the same job and stays inside the program.

### Ruby runs, and the platform disagrees

Android ends a process that does certain things Linux only refuses, such as asking to become another user, or opening one folder's descriptor twice. Ruby does those things, and expects an error it can turn into an exception. The patches give Ruby the error, so that your code sees what it would see on Linux.

These changes are the easiest to doubt, since Ruby works for most programs without them. The test Outfit uses is [ruby/spec](https://github.com/ruby/spec), the description of how Ruby behaves. If Ruby's own builds pass an example and a phone's ruby doesn't, and the phone could, something is wrong with the ruby. Each example that a ruby may fail is on [a list, with its reason](../reference/ruby-spec.md).

### Published gems are compiled for another Ruby

On Windows, C code sees the length of a String or an Array as a number of 32 or 64 bits, depending on how Ruby was built. A gem that is published compiled was built against somebody else's Ruby, and it has to agree with yours. If it doesn't, Ruby loads the gem without an error. The gem asks which items of an Array a range covers, and gets numbers that mean nothing.

On Windows, Ruby 4.1 built with Microsoft's compiler has 64-bit lengths. Built with GCC or Clang, as Outfit's rubies are, it takes a `long` for a length, and a `long` is 32 bits on Windows. [rake-compiler-dock](https://github.com/rake-compiler/rake-compiler-dock), which maintainers use to compile gems for Windows, compiles them for 64 bits, and RubyInstaller builds Ruby's master with 64. So one of Outfit's patches makes the lengths 64 bits in its Windows rubies.

rake-compiler-dock and RubyInstaller set the width with an option for the compiler, and Outfit prefers an option to a patch. Here an option doesn't go far enough. Ruby passes it on when it compiles a gem, but nothing passes it to a program that embeds Ruby, which has only Ruby's header files to go by. So the patch puts the width in a header file.

## Why patches, and not a fork

Outfit could keep a changed copy of Ruby's repository, as a fork. You would then see the result of the changes and have to work out what they were. A patch file is the change, with its reason written at the top.

Patches are also strict. `git apply` refuses a patch if any line around the change is different from what it expects, so when Ruby's maintainers rewrite something that a patch depends on, the build stops until a person looks. That happens more often than with a looser tool, and it is the point: a change that lands in the wrong place without a word is worse than one that doesn't land.

Outfit tries the patches on the newest commit of Ruby's master each day, and builds [a ruby of it](../how-to/run-on-rubys-master.md). So the trouble shows up a day after the change that caused it, and not on the day of a release.

## What this means for your program

For most programs, nothing. Ruby's language is the same, and so are its methods, except that [on iOS those that start a process fail](../reference/rubies.md#on-ios). If you suspect that a patch causes something you see, build Ruby from its source without them and compare. Each patch says at the top what it changes and why.
