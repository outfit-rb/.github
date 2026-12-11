# How to keep a ruby's notices when you ship it

A ruby contains CRuby and libraries compiled into it, such as OpenSSL, each under its license. In this guide you ship a ruby with its notices, and find the licenses you have to comply with.

## Ship the `notices` folder

Ship each ruby's `notices/` folder with the ruby, in your program's folder or in your app, and don't delete or edit what's in it. `notices/NOTICES.txt` lists every component of the ruby with its license, and contains the full text of each license; `notices/sbom.spdx.json` lists every file of the ruby.

## Read the licenses, and comply with them

Read the licenses in `NOTICES.txt`, and comply with them. The default ruby's licenses ask nothing of you beyond its `notices` folder. The opt-in ruby's licenses ask more, and whether you can do what they ask depends on how you ship; [About the two rubies and their licenses](../explanation/licenses-in-a-ruby.md) explains why. This page isn't legal advice.

## What the notices don't cover

The gems you install into a ruby, and your program, aren't in its notices. Their licenses are yours to read and comply with too.
