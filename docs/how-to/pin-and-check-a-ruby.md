# How to pin and check a ruby

A build script or CI job that downloads a ruby should get the same bytes every time, and refuse anything else. In this guide you pin a ruby by its release, URL, and SHA-256, and keep the pin current.

## Pin a release, not the newest

GitHub answers a `latest` link with the file from whichever release is newest when you ask, so you get a different file from the same link after each release. Pin a release by its tag in the URL instead:

```text
https://github.com/outfit-rb/builds/releases/download/v1.3.0/ruby-4.1.0-preview2.x86_64_linux.tar.gz
```

Every release stays on GitHub with all its files, so GitHub keeps serving a pinned URL.

## Record the file's SHA-256

The [release's page](https://github.com/outfit-rb/builds/releases) shows each file's SHA-256 beside it, as `sha256:` and 64 hexadecimal digits. Record those digits with the URL, in your build script or lockfile.

## Check the download

Check the file against the SHA-256 you recorded before you unpack it, putting the digits in place of `SHA256`:

<details open>
<summary><strong>macOS (Apple silicon)</strong></summary>

```console
% echo "SHA256  ruby-4.1.0-preview2.macos.tar.gz" | shasum -a 256 --check
ruby-4.1.0-preview2.macos.tar.gz: OK
```

When the file doesn't match, `shasum` says so and exits with a nonzero status, on which a script run with `set -e` stops.

</details>

<details>
<summary><strong>Windows (x64), in PowerShell</strong></summary>

```console
PS> (Get-FileHash ruby-4.1.0-preview2.x86_64_windows.tar.gz).Hash -eq "SHA256"
True
```

When the file doesn't match, it prints `False`. `Get-FileHash` gives the SHA-256 in capital letters, and `-eq` compares without regard to case. In a script, stop on `False`:

<!-- SPDX-SnippetBegin -->
<!-- SPDX-License-Identifier: MIT-0 -->
<!-- SPDX-SnippetCopyrightText: 2026 setdef -->
```powershell
if ((Get-FileHash ruby-4.1.0-preview2.x86_64_windows.tar.gz).Hash -ne "SHA256") { throw "ruby-4.1.0-preview2.x86_64_windows.tar.gz doesn't match its SHA-256" }
```
<!-- SPDX-SnippetEnd -->

</details>

<details>
<summary><strong>Linux (x64)</strong></summary>

```console
$ echo "SHA256  ruby-4.1.0-preview2.x86_64_linux.tar.gz" | sha256sum --check
ruby-4.1.0-preview2.x86_64_linux.tar.gz: OK
```

When the file doesn't match, `sha256sum` says so and exits with a nonzero status, on which a script run with `set -e` stops.

</details>

To see what the archive contains before you use it, read its software bill of materials, the release's `ruby-VERSION.WORD.spdx.json`: every file of the ruby, with its checksums, and the components it was built from, with their versions.

## Keep the pin current

> [!WARNING]
> A pinned ruby never gets a fix. Once a release has rubies of a newer version of Ruby, no later release has rubies of an earlier one. You only get a security fix in CRuby, or in a library compiled into a ruby such as OpenSSL, in a newer release of Outfit. Until you move your pin, you don't get fixes for vulnerabilities.

To move promptly:

1. Watch [outfit-rb/builds' releases](https://github.com/outfit-rb/builds/releases) and [its security advisories](https://github.com/outfit-rb/builds/security/advisories). Each release's notes say what changed, Ruby and its libraries included.
2. Watch Ruby's [security advisories](https://www.ruby-lang.org/en/security/), each of which lists the versions of Ruby that have its vulnerability.
3. When an advisory is about something you ship, look it up in your ruby's `spdx.json`, which lists each component with its version, to see whether the ruby you pinned includes an affected one.
4. Move the pin to the newer release: change the tag, the version of Ruby in the file's name, and the SHA-256 together.
