# Put a ruby in a Ruby program's folder

In this tutorial, we will write a short Ruby program, put a ruby and a gem in its folder, and pack the folder into one file. Whoever gets that file can run the program without installing Ruby, RubyGems, or anything else.

You need a terminal and one of these computers, whether or not Ruby is installed on it:

- a Mac with Apple silicon and macOS 26 or later
- an x86-64 PC with a glibc Linux, such as Ubuntu, Debian, or Fedora
- an x86-64 PC with Windows, where the terminal is PowerShell

Most of the commands are the same on all three. Where they differ, open the part for your system. There, the first character of a line you type is your terminal's prompt: `%` on macOS, `$` on Linux, and `>` in PowerShell. Type what comes after it. The other lines are what the command prints.

## Write the program

First, make a folder named `words`, and go into it:

```sh
mkdir words
cd words
```

On Windows, `mkdir` answers with the details of the folder it made.

Our program counts the words in a text. Save this in the folder as `words.rb`:

<!-- SPDX-SnippetBegin
SPDX-SnippetCopyrightText: 2026 setdef
SPDX-License-Identifier: MIT-0 -->
```ruby
# Prints the five most frequent words in a text file.
text = File.read(ARGV.fetch(0))
counts = text.downcase.scan(/[a-z']+/).tally

counts.sort_by { |word, count| [-count, word] }.first(5).each do |word, count|
  puts "#{count}  #{word}"
end
```
<!-- SPDX-SnippetEnd -->

It needs something to count. Save this beside it, as `boat.txt`:

```text
Row, row, row your boat,
Gently down the stream.
Merrily, merrily, merrily, merrily,
Life is but a dream.
```

## Put a ruby beside it

Now download a ruby, and the list of checksums of the files in its release. Then check that the ruby arrived whole. `curl` also shows its progress, which these pages leave out.

<details>
<summary>macOS</summary>

```console
% curl -LO https://github.com/outfit-rb/builds/releases/download/v0.5.3/ruby-4.1.0-preview2.macos.tar.gz
% curl -LO https://github.com/outfit-rb/builds/releases/download/v0.5.3/SHA256SUMS
% sha256sum -c --ignore-missing SHA256SUMS
ruby-4.1.0-preview2.macos.tar.gz: OK
```

If the last line doesn't end in `OK`, delete both files and download them again. Then unpack the ruby into a folder named `ruby`, and ask it for its version:

```console
% mkdir ruby
% tar -xzf ruby-4.1.0-preview2.macos.tar.gz -C ruby --strip-components=1
% rm ruby-4.1.0-preview2.macos.tar.gz SHA256SUMS
% ruby/bin/ruby -v
ruby 4.1.0preview2 (2026-12-08 master 30054fe83a) +PRISM [arm64-darwin25]
```

</details>

<details>
<summary>Linux</summary>

```console
$ curl -LO https://github.com/outfit-rb/builds/releases/download/v0.5.3/ruby-4.1.0-preview2.x86_64_linux.tar.gz
$ curl -LO https://github.com/outfit-rb/builds/releases/download/v0.5.3/SHA256SUMS
$ sha256sum -c --ignore-missing SHA256SUMS
ruby-4.1.0-preview2.x86_64_linux.tar.gz: OK
```

If the last line doesn't end in `OK`, delete both files and download them again. Then unpack the ruby into a folder named `ruby`, and ask it for its version:

```console
$ mkdir ruby
$ tar -xzf ruby-4.1.0-preview2.x86_64_linux.tar.gz -C ruby --strip-components=1
$ rm ruby-4.1.0-preview2.x86_64_linux.tar.gz SHA256SUMS
$ ruby/bin/ruby -v
ruby 4.1.0preview2 (2026-12-08 master 30054fe83a) +PRISM [x86_64-linux]
```

</details>

<details>
<summary>Windows</summary>

```console
> curl.exe -LO https://github.com/outfit-rb/builds/releases/download/v0.5.3/ruby-4.1.0-preview2.x86_64_windows.tar.gz
> curl.exe -LO https://github.com/outfit-rb/builds/releases/download/v0.5.3/SHA256SUMS
> $sum = (Get-FileHash ruby-4.1.0-preview2.x86_64_windows.tar.gz).Hash
> (Select-String $sum SHA256SUMS).Line.Split()[-1]
ruby-4.1.0-preview2.x86_64_windows.tar.gz
```

The last command looks in the list for your download's checksum, and prints the name of the file it is for. If it prints anything else, delete both files and download them again. Then unpack the ruby into a folder named `ruby`, and ask it for its version:

```console
> mkdir ruby
> tar -xzf ruby-4.1.0-preview2.x86_64_windows.tar.gz -C ruby --strip-components=1
> rm ruby-4.1.0-preview2.x86_64_windows.tar.gz, SHA256SUMS
> ruby/bin/ruby -v
ruby 4.1.0preview2 (2026-12-08 master 30054fe83a) +PRISM [x64-mingw-ucrt]
```

</details>

Notice that we didn't install anything. This ruby is a folder, and we ran the program in its `bin`.

## Run the program

Give that ruby our program, and the text to count:

```sh
ruby/bin/ruby words.rb boat.txt
```

It prints:

```text
4  merrily
3  row
1  a
1  boat
1  but
```

## Write a launcher

Nobody should have to type the path of a ruby to count words. We'll write a launcher: a script that finds the ruby in its folder, wherever that folder is, and has it run our program. It clears the variables `RUBYOPT` and `RUBYLIB` first, because the person who gets our program may have set them for another Ruby.

<details>
<summary>macOS</summary>

Save this as `words`, with no extension:

<!-- SPDX-SnippetBegin
SPDX-SnippetCopyrightText: 2026 setdef
SPDX-License-Identifier: MIT-0 -->
```sh
#!/bin/sh
unset RUBYOPT RUBYLIB
here="$(dirname "$(readlink -f "$0")")"
exec "$here/ruby/bin/ruby" "$here/words.rb" "$@"
```
<!-- SPDX-SnippetEnd -->

Then let macOS run it as a program:

```console
% chmod +x words
```

</details>

<details>
<summary>Linux</summary>

Save this as `words`, with no extension:

<!-- SPDX-SnippetBegin
SPDX-SnippetCopyrightText: 2026 setdef
SPDX-License-Identifier: MIT-0 -->
```sh
#!/bin/sh
unset RUBYOPT RUBYLIB
here="$(dirname "$(readlink -f "$0")")"
exec "$here/ruby/bin/ruby" "$here/words.rb" "$@"
```
<!-- SPDX-SnippetEnd -->

Then let Linux run it as a program:

```console
$ chmod +x words
```

</details>

<details>
<summary>Windows</summary>

Save this as `words.cmd`:

<!-- SPDX-SnippetBegin
SPDX-SnippetCopyrightText: 2026 setdef
SPDX-License-Identifier: MIT-0 -->
```bat
@echo off
setlocal
set RUBYOPT=
set RUBYLIB=
"%~dp0ruby\bin\ruby.exe" "%~dp0words.rb" %*
```
<!-- SPDX-SnippetEnd -->

</details>

Now our program has a name:

```sh
./words boat.txt
```

It prints the same five words.

## Add a gem

A table would be easier to read, and the gem `terminal-table` draws one. Install it with the `gem` command in our folder:

```sh
ruby/bin/gem install terminal-table --no-document
```

After a few seconds, it prints something like this:

```text
Successfully installed unicode-emoji-4.3.0
Successfully installed unicode-display_width-3.3.0
Successfully installed terminal-table-4.1.0
3 gems installed
```

RubyGems put all three gems inside our `ruby` folder, so they go wherever the folder goes. Change `words.rb` to draw the table:

<!-- SPDX-SnippetBegin
SPDX-SnippetCopyrightText: 2026 setdef
SPDX-License-Identifier: MIT-0 -->
```ruby
# Prints the five most frequent words in a text file.
require "terminal-table"

text = File.read(ARGV.fetch(0))
counts = text.downcase.scan(/[a-z']+/).tally
rows = counts.sort_by { |word, count| [-count, word] }.first(5)

puts Terminal::Table.new(headings: ["Word", "Count"], rows:)
```
<!-- SPDX-SnippetEnd -->

Run it again:

```sh
./words boat.txt
```

This time, it prints:

```text
+---------+-------+
| Word    | Count |
+---------+-------+
| merrily | 4     |
| row     | 3     |
| a       | 1     |
| boat    | 1     |
| but     | 1     |
+---------+-------+
```

## Give it to someone

Leave the folder, and pack it into one file:

```sh
cd ..
tar -czf words.tar.gz words
```

`words.tar.gz` is what you would send. Let's receive it ourselves, and unpack it in another folder:

```sh
mkdir elsewhere
tar -xzf words.tar.gz -C elsewhere
```

Now run the program without your terminal's settings, so that it can't find any other Ruby or gem you have:

<details>
<summary>macOS</summary>

```console
% env -i elsewhere/words/words elsewhere/words/boat.txt
```

</details>

<details>
<summary>Linux</summary>

```console
$ env -i elsewhere/words/words elsewhere/words/boat.txt
```

</details>

<details>
<summary>Windows</summary>

```console
> cmd /c "set PATH=& set GEM_HOME=& elsewhere\words\words.cmd elsewhere\words\boat.txt"
```

</details>

It prints the same table, from another folder. If Ruby says `cannot load such file -- terminal-table` instead, a `GEM_HOME` in your terminal's settings sent the gem to another folder. Unset it, and go back to [Add a gem](#add-a-gem).

You have made a Ruby program that runs on a computer with no Ruby. Everything it needs is in its folder, and the folder can go anywhere.

## Where to go next

- Your file runs on computers like yours. To make one for each system, see [How to package a program for macOS, Linux, and Windows](../how-to/package-a-program.md).
- RubyGems has to compile some gems. [How to install a gem with a native extension](../how-to/install-a-native-gem.md) says what to install first.
- When you send the file to someone, you distribute the software in the ruby. Read [Licenses in a ruby](../explanation/licenses-in-a-ruby.md).
- [Rubies that run from any folder](../explanation/rubies-that-run-from-any-folder.md) explains how a ruby can move.
