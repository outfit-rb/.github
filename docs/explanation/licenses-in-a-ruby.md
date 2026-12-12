# About the two rubies and their licenses

When you give a program its ruby, you give people CRuby and every library inside it, and with each one, the conditions of its license. Outfit publishes two rubies for every platform, so that you choose how much of that you take on.

## What a license asks of you

Most licenses in a ruby ask one thing of whoever passes the ruby on: keep their notices with it. Every ruby carries its `notices` folder, with each component's license and notice in `NOTICES.txt` and every file listed in `sbom.spdx.json`. Ship the folder, and those licenses ask nothing more.

Some licenses ask for something only you can do. Depending on the license, you might have to show a credit wherever your app shows credits, write your app's terms so that users may change or reverse-engineer part of it, tell users the license applies somewhere they'll see it, or let them replace a library inside your app. Outfit can't do any of that for you: you write your app, its terms, and its screens.

## The default ruby and the opt-in ruby

The **default ruby** holds only code whose licenses ask nothing beyond its `notices` folder. That holds in any app, through any store, the App Store included: none of those licenses forbids the terms or the copy protection a store adds. It's the ruby you get unless you choose the other.

The **opt-in ruby** holds everything the default ruby does, plus code under licenses that ask more of you, where that code is worth it. GMP, for example, makes arithmetic on very large Integers faster, and libxcrypt lets `String#crypt` accept more hash formats on glibc Linux. Choose it when you'll do what its licenses ask.

Both rubies run every program and every gem, including precompiled native extensions and HTTPS. The opt-in ruby may be faster, or handle more edge cases, but nothing works only in it. Both carry the same CA certificates, from the Common CA Database, whose license asks only that its text come with the certificates.

## Why two rubies, and not one

One ruby with only the first kind of license would leave you without the speed that GMP brings, even when you'd gladly meet its license. One ruby with everything would put duties on every developer who ships it, including the many who never chose them, and some organizations refuse such code outright.

Outfit can't make a single ruby and let you add parts later, because code like GMP is compiled into a ruby's binaries: it's either in the build or not. So each kind of ruby is built and checked whole, as you'll ship it.

## Where you ship matters

App stores add their terms and copy protection. The default ruby's licenses don't forbid either. Some of the opt-in ruby's licenses ask things a store's terms can get in the way of, so whether you can meet them depends on how you ship: through the App Store, from your website, or onto your device with Xcode. That's yours to work out from the licenses.

A ruby that mise installs on your computer stays there, and the conditions the opt-in ruby's licenses add apply only when you distribute it. That's why [How to install Outfit's rubies with mise](../how-to/install-with-mise.md) says to install the opt-in ruby with mise, unless you'll distribute the default one.

## How Outfit decides

Outfit reads every license in full before a ruby holds code under it, and publishes [each ruling, with its reasons](https://github.com/outfit-rb/build-tools/blob/trunk/docs/contributors/licensing.md). Outfit isn't a lawyer, though, and these pages aren't legal advice: read the licenses in your ruby's `notices`, and comply with them. [What a release holds](../reference/releases.md) lists each ruby's files.
