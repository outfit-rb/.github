# How to download rubies from a tool

This guide shows you how to have a tool, such as a packager, an installer, or a version manager, find the newest ruby for a platform, download it, check it, and unpack it. You don't need a GitHub account or token, and the tool doesn't use GitHub's API, so the API's rate limits don't apply.

## Choose a platform

[Each platform has a word](../reference/releases.md#platforms) in its files' names. For the computer your tool runs on, it is:

| System | Processor | C library | Word |
| - | - | - | - |
| macOS | arm64 | | `macos` |
| Linux | x86-64 or arm64 | glibc | `x86_64_linux` or `arm64_linux` |
| Linux | x86-64 or arm64 | musl | `x86_64_linux_musl` or `arm64_linux_musl` |
| Windows | x86-64 or ARM64 | | `x86_64_windows` or `arm64_windows` |

On Linux, tell the two C libraries apart before you download, since a ruby for one doesn't start on the other. Where the C library is glibc, `getconf GNU_LIBC_VERSION` prints its version, so your tool can also check that it is new enough.

## Download the newest ruby

Don't write a ruby's file name into your tool: the name has the version of Ruby in it, so it changes. Read it from `SHA256SUMS`, whose name stays the same.

1. Request `https://github.com/outfit-rb/builds/releases/latest/download/SHA256SUMS`, and keep the URL of the first redirect. It is the same file of the newest release, by the release's tag. Take the ruby from there too, so that a release published while your tool runs can't mix the files of two releases.
2. Find the line that ends with a period, the platform's word, and `.tar.gz`. It has the checksum and the file's name. With the period, `macos` doesn't match `macos_optin`.
3. Download the file, and compare its SHA-256 with the line's before you open it.
4. Unpack it. Everything in it is in one folder, `ruby-WORD`.

In Ruby, with only the standard library, that is:

<!-- SPDX-SnippetBegin
SPDX-SnippetCopyrightText: 2026 setdef
SPDX-License-Identifier: MIT-0 -->
```ruby
# Usage: ruby fetch_ruby.rb PLATFORM FOLDER
# Puts the newest ruby for PLATFORM, such as macos, in FOLDER.
require "digest"
require "fileutils"
require "net/http"
require "open-uri"

LATEST = "https://github.com/outfit-rb/builds/releases/latest/download/SHA256SUMS"
TIMEOUTS = { open_timeout: 10, read_timeout: 60 }.freeze

platform, folder = ARGV

warn "Asking GitHub for the newest release of outfit-rb/builds"
sums = Net::HTTP.start("github.com", use_ssl: true, **TIMEOUTS) { |http| http.head(URI(LATEST).path)["location"] }
line = URI.open(sums, **TIMEOUTS, &:read).lines(chomp: true).find { |each| each.end_with?(".#{platform}.tar.gz") }
abort "The release has no ruby for #{platform}" unless line

checksum, name = line.split
url = sums.sub("SHA256SUMS", name)
warn "Downloading #{url}"
FileUtils.mkdir_p(folder)
archive = File.join(folder, name)
URI.open(url, "rb", **TIMEOUTS) { |download| IO.copy_stream(download, archive) }

unless Digest::SHA256.file(archive).hexdigest == checksum
  File.delete(archive)
  abort "#{name} doesn't have the checksum the release lists. Try again."
end

system("tar", "-xzf", archive, "-C", folder, exception: true)
File.delete(archive)
puts File.join(folder, "ruby-#{platform}")
```
<!-- SPDX-SnippetEnd -->

It says on standard error what it is about to do, and prints the ruby's folder:

```console
% ruby fetch_ruby.rb macos vendor
Asking GitHub for the newest release of outfit-rb/builds
Downloading https://github.com/outfit-rb/builds/releases/download/v0.3.10/ruby-4.1.0-preview2.macos.tar.gz
vendor/ruby-macos
```

For rubies of Ruby's master, put `outfit-rb/builds-dev` in the URL. A release there can lack a platform, so handle a platform with no line in `SHA256SUMS`, as the example does.

If your tool works with one version of Ruby only, compare it with the version in the file's name before you download. Outfit builds the newest release of Ruby alone, so a new minor version takes the place of the one before it in outfit-rb/builds. The earlier releases stay where they are.

## Keep everyone on one ruby

To give everyone the same ruby until you choose another, keep two things in your tool: the URL with the tag, and the checksum. The file at a URL with a tag never changes.

## Tell people what they get

If your tool puts a ruby into something that its users distribute, tell them so, and point them to the ruby's `notices` folder and to [Licenses in a ruby](../explanation/licenses-in-a-ruby.md).
