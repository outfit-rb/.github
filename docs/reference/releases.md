# Releases

Outfit publishes its rubies as files of GitHub releases, in two repositories.

| Repository | Its rubies are built from | A release comes out |
| - | - | - |
| [outfit-rb/builds](https://github.com/outfit-rb/builds/releases) | Ruby's newest stable release | when anything a ruby is built from changes |
| [outfit-rb/builds-dev](https://github.com/outfit-rb/builds-dev/releases) | a commit of Ruby's master | each day, and when the patches or the build change |

A release of outfit-rb/builds has the rubies of every platform. A release of outfit-rb/builds-dev leaves out each platform whose ruby didn't build that day, or failed an example of ruby/spec that isn't [on its platform's list](ruby-spec.md), and an [issue](https://github.com/outfit-rb/builds-dev/issues) there says what failed.

Every ruby is [patched](patches.md). No published file is ever changed: a fix is a new release.

## Platforms

A platform's word is in the name of each of its files.

| Word | Platform in RubyGems | Runs on |
| - | - | - |
| `macos` | `arm64-darwin` | macOS 26 or later, on Apple silicon |
| `x86_64_linux` | `x86_64-linux` | Linux with glibc 2.28 or later |
| `arm64_linux` | `aarch64-linux` | Linux with glibc 2.39 or later; its opt-in ruby, glibc 2.28 or later |
| `x86_64_linux_musl` | `x86_64-linux-musl` | Linux with musl, such as Alpine |
| `arm64_linux_musl` | `aarch64-linux-musl` | Linux with musl, such as Alpine |
| `x86_64_windows` | `x64-mingw-ucrt` | Windows on x86-64 |
| `arm64_windows` | `aarch64-mingw-ucrt` | Windows on ARM64 |
| `ios` | | iOS and iPadOS 15 or later, on arm64 devices, and the Simulator on Apple silicon |
| `android` | | Android 14 (API level 34) or later, for the ABIs `arm64-v8a` and `x86_64` |

`getconf GNU_LIBC_VERSION` prints a Linux computer's version of glibc.

There is no ruby for a Mac with an Intel processor.

## Files

Each platform has two rubies: the default ruby, and an opt-in ruby, whose files have `_optin` after the platform's word. [Two rubies for each platform](../explanation/licenses-in-a-ruby.md#two-rubies-for-each-platform) says how they differ. The files of the default ruby for macOS are:

| File | Contents |
| - | - |
| `ruby-4.1.0.macos.tar.gz` | the ruby, in a folder named `ruby-macos` |
| `ruby-4.1.0.macos.notices.txt` | its `notices/NOTICES.txt`: each component, with its license and the license's text |
| `ruby-4.1.0.macos.spdx.json` | its `notices/sbom.spdx.json`: a software bill of materials in SPDX 2.3 |

A ruby with code whose license requires its source has a fourth file, such as `ruby-4.1.0.x86_64_windows.sources.tar.gz`, with the same files as the ruby's `notices/sources`. The Windows rubies have one, and so does every opt-in ruby.

The folder in an archive is named for the platform alone, `ruby-WORD` or `ruby-WORD_optin`, whatever the version.

`SHA256SUMS` lists the SHA-256 of every file of the release, one to a line, in the format `sha256sum -c` reads.

## Versions

A file is named for the version of Ruby in it, such as `4.1.0`, or `4.1.0-dev` for Ruby's master. The releases of outfit-rb/builds before the one with Ruby 4.1.0 have its previews, such as `4.1.0-preview2`.

A release has a version of its own, which is its tag, such as `v1.2.3`. It follows [Semantic Versioning](https://semver.org):

| Change in outfit-rb/builds | Example | Version that rises |
| - | - | - |
| Ruby's next major or minor version | 4.2.0 after 4.1.5 | major |
| a platform taken out, or a change to the files' names or layout | | major |
| a newer release of the same minor version of Ruby | 4.1.1 after 4.1.0 | minor |
| a platform added | | minor |
| a newer version of anything else a ruby is built from | a newer OpenSSL | minor |
| a fix, with none of the other changes | a license added to a ruby's notices | patch |

In outfit-rb/builds-dev, a newer commit of Ruby's master raises the minor version, whatever it changes in Ruby. A platform that a release leaves out because its ruby failed that day isn't taken out. The other rows are the same.

Before version 1.0.0 of either repository, a change that would raise the major version raises the minor one, and any other change raises the patch version.

Each release's notes list what changed.

## URLs

A file of one release is at its repository's `releases/download`, then the release's tag, then the file's name:

```text
https://github.com/outfit-rb/builds/releases/download/v1.0.0/ruby-4.1.0.macos.tar.gz
https://github.com/outfit-rb/builds-dev/releases/download/v0.4.7/ruby-4.1.0-dev.macos.tar.gz
```

A file of the newest release is at `releases/latest/download`, then the file's name. The list of the newest release's files, whose name never changes, is at:

```text
https://github.com/outfit-rb/builds/releases/latest/download/SHA256SUMS
```

A `latest` URL of a ruby stops working when a release has a newer version of Ruby, because the file's name changes.

## Attestations

GitHub signs an attestation of each release, which lists the SHA-256 of every file in it. It shows that a file is the one in that release of that repository. It doesn't say which workflow built the file, or from what source. mise checks it when it [installs a ruby from the repository](../how-to/install-with-mise.md).
