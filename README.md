# Overview

A community built around all jailbreaks, reverse engineering and security for Apple products.  It
was created by the core [checkra1n](https://checkra.in) team but is owned by the community (in part due to `checkm8`
being a useful tool for research for years to come).

## Community wiki

[Search the wiki](https://hackdiffe.rent/knowledge) or read
[Site info](SITE-INFO.md) to learn how to propose a correction, review a change and trace a record to its source.

## The Hack Different App

Our app brings the community's events, meetups and venues to your pocket, on iPhone and Android.

{% include app_downloads.html %}

### iPhone (public beta)

Install [TestFlight](https://apps.apple.com/app/testflight/id899247664) from the App Store first, then open
the invite on your iPhone: [testflight.apple.com/join/vHrrYkMJ](https://testflight.apple.com/join/vHrrYkMJ).

### Android

{% if site.android_app_url and site.android_app_url != "" %}Get it on your Android phone: [{{ site.android_app_url }}]({{ site.android_app_url }}).{% else %}The Android app is on its way. Watch the Discord for the release.{% endif %}

Found a bug?  Send feedback from TestFlight (take a screenshot in the app) or tell us on the Discord.

## The Discord Server

[Join the Discord Server](https://discord.gg/NAxRYvysuc) - [HOWTO: Add GitHub to your Discord profile](LINKING)

{% include discord.html %}

### [Hacky](https://bot.hackdiffe.rent) - The Poor Man's Jarvis

Hacky is our snarky bot for the Discord server.  It is open source, documented at
[https://bot.hackdiffe.rent](https://bot.hackdiffe.rent) and the code is hosted at
[hack-different/hacky-bot](https://github.com/hack-different/hacky-bot).

### Rules

Writing out some rules:

> 0. Use common sense and behave yourself.
> 0. No "drama" (i.e. arguments that do not seek a solution).
> 0. This is NOT a jailbreak support server. Do not ask for customer support here.
> 0. This should be obvious, but no dealing with illegal material here.
> 0. Do not ask for ETA.
> 0. Do not ask for iCloud lock bypass.
> 0. If an admin or mod asks you to change your behaviour, don't make them ask twice.

Violations may result in either a polite warning, a kick, or a ban at the team's discretion

## Events and Meetups

Hack Different's meetups, from conference get-togethers to local hangouts, are organized on
[AudienceKit](https://audiencekit.io). Organizers manage the community's venues and events in the
[Hack Different console](https://admin.hackdiffe.rent), and can sign in with Discord.

## Research Tools

Projects from the wider community that we recommend for Apple security research.

### [darwin-vm](https://github.com/jprx/darwin-vm) - Emulated iOS and macOS kernels

An MIT-licensed emulator built on [qemu-sptm](https://github.com/jprx/qemu-sptm), a fork of QEMU.  It boots iOS and
macOS 26 and 27 kernels for A14 through A19 iPhones and M1 through M5 Macs, emulating SPTM, TXM and MIE, with GDB
support for kernel debugging.  It boots to a root shell; there is no GUI, GPU or display.

## Apple Knowledge

[Access the Knowledge](https://docs.hackdiffe.rent/)

[Fork and PR](https://github.com/hack-different/apple-knowledge)

The Apple Knowledge documentation project is a repository of writeups and knowledge for Apple hardware and software.
Pull requests are accepted and reviewed by core team and `#Legit` members.

## Homebrew Tap

We maintain a [brew](https://brew.sh) tap of jailbreak specific tools.

Taping is quick and easy with `brew tap hack-different/jailbreak`

Information about the tap can be found at
[hack-different/homebrew-jailbreak](https://github.com/hack-different/homebrew-jailbreak) and is documented
at [tap.hackdiffe.rent](https://tap.hackdiffe.rent/)
