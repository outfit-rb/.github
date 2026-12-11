# Put a ruby in a Ruby program's folder

A Ruby program usually runs only where a ruby is installed: on your computer, rbenv, mise, RubyInstaller, or your system's package manager installed a ruby at a path of its choosing, and your shell finds its `ruby` there when you run the program. In this tutorial we give a program a ruby inside the program's folder instead, and see that the program runs wherever we move the folder.

We'll download a ruby, put it in a folder with a three-line program, install a gem into it, and then move the whole folder somewhere else and run the program there.

You need a terminal on one of these computers, and an internet connection. You don't need a ruby installed, and if you have one, we won't use it. Open the steps for your computer:

- a Mac with Apple silicon, in Terminal;
- a Windows PC with an x64 processor, in PowerShell;
- a Linux PC with an x64 processor, in a terminal.

Lines that begin with `%`, `$`, or `PS>` are commands: type what follows the prompt, and press Enter. The lines after a command are what it prints.

<details open>
<summary><strong>macOS (Apple silicon)</strong></summary>

## Download a ruby

In Terminal, in a folder of your choice, download Outfit's macOS ruby and unpack it:

```console
% curl -LO https://github.com/outfit-rb/builds/releases/latest/download/ruby-4.1.0-preview2.macos.tar.gz
% tar -xzf ruby-4.1.0-preview2.macos.tar.gz
```

`tar` makes one folder, `ruby-macos`. Run the `ruby` program inside it:

```console
% ruby-macos/bin/ruby -v
ruby 4.1.0preview2 (2026-12-08 master 30054fe83a) +PRISM [arm64-darwin25]
```

Notice that we typed the path to this ruby. That's how we'll run it throughout: by its path, never as plain `ruby`, so we always know which ruby we're running.

## Give the program its ruby

Make a folder for the program, and move the ruby into it under the name `ruby`:

```console
% mkdir greeter
% mv ruby-macos greeter/ruby
```

We renamed the ruby's folder and moved it, and changed nothing inside it. Check that its `ruby` still runs:

```console
% greeter/ruby/bin/ruby -v
ruby 4.1.0preview2 (2026-12-08 master 30054fe83a) +PRISM [arm64-darwin25]
```

## Install a gem into the ruby

Install the `humanize` gem with this ruby's own `gem` command:

```console
% greeter/ruby/bin/gem install humanize -v 3.1.0 --no-document
Successfully installed humanize-3.1.0
1 gem installed
```

Because we used `greeter/ruby/bin/gem`, `gem` installed it into `greeter/ruby`, and nowhere else on your Mac.

## Write the program

Save this as `greeter/greet.rb`:

<!-- SPDX-SnippetBegin -->
<!-- SPDX-License-Identifier: MIT-0 -->
<!-- SPDX-SnippetCopyrightText: 2026 setdef -->
```ruby
require "humanize"

puts "Hello! #{1234.humanize} people have Ruby #{RUBY_VERSION} now."
```
<!-- SPDX-SnippetEnd -->

Run it with the program's ruby:

```console
% greeter/ruby/bin/ruby greeter/greet.rb
Hello! one thousand, two hundred and thirty-four people have Ruby 4.1.0 now.
```

## Move the whole program

Now move the program, with its ruby and the gem, to another folder:

```console
% mkdir elsewhere
% mv greeter elsewhere/
```

Before you run it, predict: will `ruby` find CRuby's library, the standard library, and the gem we installed, now that every one of them is at a different path?

```console
% elsewhere/greeter/ruby/bin/ruby elsewhere/greeter/greet.rb
```

Run it, then open the answer.

<details>
<summary>What it prints</summary>

```console
Hello! one thousand, two hundred and thirty-four people have Ruby 4.1.0 now.
```

It finds them all. `greeter` is now a program you can copy to another Mac with Apple silicon, one with no ruby at all, and run there the same way.

</details>

</details>

<details>
<summary><strong>Windows (x64)</strong></summary>

## Download a ruby

In PowerShell, in a folder of your choice, download Outfit's Windows ruby and unpack it. Type `curl.exe`, not `curl`, which in Windows PowerShell is another command:

```console
PS> curl.exe -LO https://github.com/outfit-rb/builds/releases/latest/download/ruby-4.1.0-preview2.x86_64_windows.tar.gz
PS> tar -xzf ruby-4.1.0-preview2.x86_64_windows.tar.gz
```

`tar` makes one folder, `ruby-x86_64_windows`. Run the `ruby` program inside it:

```console
PS> .\ruby-x86_64_windows\bin\ruby -v
ruby 4.1.0preview2 (2026-12-08 master 30054fe83a) +PRISM [x64-mingw-ucrt]
```

Notice that we typed the path to this ruby. That's how we'll run it throughout: by its path, never as plain `ruby`, so we always know which ruby we're running.

## Give the program its ruby

Make a folder for the program, and move the ruby into it under the name `ruby`. PowerShell lists the folder `mkdir` makes:

```console
PS> mkdir greeter
PS> Move-Item ruby-x86_64_windows greeter\ruby
```

We renamed the ruby's folder and moved it, and changed nothing inside it. Check that its `ruby` still runs:

```console
PS> .\greeter\ruby\bin\ruby -v
ruby 4.1.0preview2 (2026-12-08 master 30054fe83a) +PRISM [x64-mingw-ucrt]
```

## Install a gem into the ruby

Install the `humanize` gem with this ruby's own `gem` command:

```console
PS> .\greeter\ruby\bin\gem install humanize -v 3.1.0 --no-document
Successfully installed humanize-3.1.0
1 gem installed
```

Because we used `greeter\ruby\bin\gem`, `gem` installed it into `greeter\ruby`, and nowhere else on your PC.

## Write the program

Save this as `greeter\greet.rb`:

<!-- SPDX-SnippetBegin -->
<!-- SPDX-License-Identifier: MIT-0 -->
<!-- SPDX-SnippetCopyrightText: 2026 setdef -->
```ruby
require "humanize"

puts "Hello! #{1234.humanize} people have Ruby #{RUBY_VERSION} now."
```
<!-- SPDX-SnippetEnd -->

Run it with the program's ruby:

```console
PS> .\greeter\ruby\bin\ruby greeter\greet.rb
Hello! one thousand, two hundred and thirty-four people have Ruby 4.1.0 now.
```

## Move the whole program

Now move the program, with its ruby and the gem, to another folder. As before, PowerShell lists the folder `mkdir` makes:

```console
PS> mkdir elsewhere
PS> Move-Item greeter elsewhere\
```

Before you run it, predict: will `ruby` find CRuby's library, the standard library, and the gem we installed, now that every one of them is at a different path?

```console
PS> .\elsewhere\greeter\ruby\bin\ruby elsewhere\greeter\greet.rb
```

Run it, then open the answer.

<details>
<summary>What it prints</summary>

```console
Hello! one thousand, two hundred and thirty-four people have Ruby 4.1.0 now.
```

It finds them all. `greeter` is now a program you can copy to another x64 Windows PC, one with no ruby at all, and run there the same way.

</details>

</details>

<details>
<summary><strong>Linux (x64)</strong></summary>

## Download a ruby

In a terminal, in a folder of your choice, download Outfit's Linux ruby and unpack it:

```console
$ curl -LO https://github.com/outfit-rb/builds/releases/latest/download/ruby-4.1.0-preview2.x86_64_linux.tar.gz
$ tar -xzf ruby-4.1.0-preview2.x86_64_linux.tar.gz
```

`tar` makes one folder, `ruby-x86_64_linux`. Run the `ruby` program inside it:

```console
$ ruby-x86_64_linux/bin/ruby -v
ruby 4.1.0preview2 (2026-12-08 master 30054fe83a) +PRISM [x86_64-linux]
```

Notice that we typed the path to this ruby. That's how we'll run it throughout: by its path, never as plain `ruby`, so we always know which ruby we're running.

## Give the program its ruby

Make a folder for the program, and move the ruby into it under the name `ruby`:

```console
$ mkdir greeter
$ mv ruby-x86_64_linux greeter/ruby
```

We renamed the ruby's folder and moved it, and changed nothing inside it. Check that its `ruby` still runs:

```console
$ greeter/ruby/bin/ruby -v
ruby 4.1.0preview2 (2026-12-08 master 30054fe83a) +PRISM [x86_64-linux]
```

## Install a gem into the ruby

Install the `humanize` gem with this ruby's own `gem` command:

```console
$ greeter/ruby/bin/gem install humanize -v 3.1.0 --no-document
Successfully installed humanize-3.1.0
1 gem installed
```

Because we used `greeter/ruby/bin/gem`, `gem` installed it into `greeter/ruby`, and nowhere else on your PC.

## Write the program

Save this as `greeter/greet.rb`:

<!-- SPDX-SnippetBegin -->
<!-- SPDX-License-Identifier: MIT-0 -->
<!-- SPDX-SnippetCopyrightText: 2026 setdef -->
```ruby
require "humanize"

puts "Hello! #{1234.humanize} people have Ruby #{RUBY_VERSION} now."
```
<!-- SPDX-SnippetEnd -->

Run it with the program's ruby:

```console
$ greeter/ruby/bin/ruby greeter/greet.rb
Hello! one thousand, two hundred and thirty-four people have Ruby 4.1.0 now.
```

## Move the whole program

Now move the program, with its ruby and the gem, to another folder:

```console
$ mkdir elsewhere
$ mv greeter elsewhere/
```

Before you run it, predict: will `ruby` find CRuby's library, the standard library, and the gem we installed, now that every one of them is at a different path?

```console
$ elsewhere/greeter/ruby/bin/ruby elsewhere/greeter/greet.rb
```

Run it, then open the answer.

<details>
<summary>What it prints</summary>

```console
Hello! one thousand, two hundred and thirty-four people have Ruby 4.1.0 now.
```

It finds them all. `greeter` is now a program you can copy to another x64 Linux PC with glibc 2.28 or later, one with no ruby at all, and run there the same way.

</details>

</details>

## What we did

We put a ruby in a program's folder, installed a gem into that ruby, and moved the program, ruby and all, to a folder where it ran just as before. An Outfit ruby's `ruby` looks for everything it needs in the ruby's folder, wherever that is when it starts; if you're curious how, read [About rubies that run from any folder](../explanation/rubies-that-run-from-any-folder.md). You're ready to [ship a program for several platforms](../how-to/ship-a-program.md).
