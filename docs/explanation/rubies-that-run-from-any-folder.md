# About rubies that run from any folder

When rbenv or a system's package manager builds or installs a ruby, it writes into the ruby the paths of CRuby's library, the standard library, and the gems. Move that ruby, or copy it to another computer, and its `ruby` still looks for them at those paths. That's fine for a ruby you use on the computer it was built for, and it's why giving a Ruby program to someone usually means asking them to install a ruby first.

An Outfit ruby's `ruby` works out where the ruby's files are each time it starts. That's why the program in [the tutorial](../tutorials/give-a-program-a-ruby.md) still ran after you moved its folder.

## CRuby's prefix comes from the path of its library

Outfit's build configures each ruby with CRuby's `--enable-load-relative`. With it, CRuby takes its prefix, the folder that holds its `lib/` and the rest, from the path of the file that holds CRuby's library, `libruby`, which it reads when it starts. From that prefix CRuby works out `RbConfig.ruby`, `$LOAD_PATH`, and the folder `gem` installs into, so all of them change when you move the folder.

On a phone, the system puts CRuby's library where it chooses, apart from the ruby's other files. So a program that embeds CRuby there tells it where the ruby's root is, with `ruby_embed_libruby_path`, before CRuby starts.

On Android and Linux, the library can sit apart from the ruby's `lib/ruby` as well. An Android app's native libraries, its `ruby` program and `libruby` among them, go in one folder, apart from the ruby's files, and the app starts the program through a link in the ruby's `bin/`, such as `ROOT/bin/ruby`. The path of `libruby` then leads to a prefix that holds none of CRuby's library folders, so CRuby takes its prefix from the path the program was started by instead: `ROOT/bin/ruby` gives `ROOT`. Where the prefix from `libruby`'s path holds a library folder, CRuby keeps it, and a program that sets `ruby_embed_libruby_path` keeps that path. [When it is `NULL`](../reference/patches.md#ruby_embed_libruby_path) gives the paths CRuby tries, in order, how a path counts, and when CRuby takes none.

## The loader finds CRuby's library for each extension

A native extension, such as `openssl.so`, needs CRuby's library too, and each system's dynamic loader finds a library its own way:

- On macOS, the install name of CRuby's library, in the library and in every extension, is `@rpath/libruby.4.1.dylib`, so the loader gives each extension the library that the running program already loaded.
- On glibc Linux, the loader finds CRuby's library for an extension by its name, already loaded.
- On musl Linux, the loader looks for a library only along the run path in the extension that needs it, so each extension's run path is the ruby's `lib/`, relative to the extension's folder.

## OpenSSL finds the ruby's certificates

OpenSSL looks for the CA certificates it trusts at paths written into it when it was built, and those paths are wrong once a ruby moves. So each ruby includes the Common CA Database's root certificates that Mozilla trusts for TLS, as the file `cert.pem`, and its `openssl.rb` tells OpenSSL where they are before OpenSSL loads:

- On macOS, Linux, and Android, OpenSSL trusts the computer's certificates, as a native program's does, and the ruby's only on a computer that has none.
- On iOS and Windows, OpenSSL trusts the ruby's certificates.

On every platform, a file you name in `SSL_CERT_FILE`, or a folder in `SSL_CERT_DIR`, comes first.

A program that embeds a ruby can name the CA certificate file itself, with `ruby_embed_ssl_cert_file`, before CRuby starts. OpenSSL then trusts that file, on every platform, whatever the environment holds, so the program decides whether `SSL_CERT_FILE` can name another. `openssl.rb` still sets what it sets in `ENV` for a ruby's `bin/ruby`, so the Ruby code sees the same `ENV` either way. [What a program that embeds a patched ruby sets](../reference/patches.md#ruby_embed_ssl_cert_file) describes the variable.

## What the computer provides

A ruby includes CRuby and the libraries compiled into its files, such as OpenSSL, libyaml, and libffi. Its `ruby` loads the system's libraries, such as the C library, from the computer, which is why each ruby has an oldest system it runs on: macOS 26.0 for the macOS ruby, glibc 2.39 for the default ARM64 glibc Linux ruby, and glibc 2.28 for the other glibc Linux rubies.

The gems you install with a ruby's `bin/gem`, or with its `bin/bundle` into your program's folder, are in that folder wherever you move it. Nothing you install elsewhere on your computer is.
