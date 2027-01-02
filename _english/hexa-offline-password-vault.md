---
source_sha256: 371b5e48bf4cc7067edfdf21a883584ee13f97863e55a75fcf62feb80f501dcf
title: "Hexa, an Offline Password Vault I Built"
date: 2026-12-12
lang: en
translation_key: hexa-offline-password-vault
permalink: /en/2026/12/12/hexa-offline-password-vault/
description: "The three ideas behind Hexa, from offline encryption and lightweight native apps to a focus on everyday password management."
tags: [Open source, Password management, Rust]
---

I built an open-source password vault called Hexa. It runs on Windows 11 and Android 10 or later. When I save a website login, I can keep the username, password, URL, and notes together and look them up when I need them. I wanted the app to be secure, small, and simple.
<!--break-->

The name Hexa comes from hexadecimal, a notation cryptographic tools often use to represent keys and digests. I like how simple and modern it sounds.

<img src="/assets/images/2026/hexa-windows-en.png" alt="Hexa's Windows client showing a list of password records and the details of one entry" style="display:block;max-width:100%;height:auto;" />

*The Hexa Windows client with sample records.*

## Secure by keeping passwords on your own device

Once installed, Hexa runs entirely offline. It encrypts your passwords on the device and unlocks with a master password. There’s no account to create, and the app has no cloud sync, telemetry, or online update checks. You decide when to make a backup and where to restore it.

To sync between Windows and Android, export an encrypted `.pvault` file on one device and import it on the other using **the master password you used when you exported it**. Once confirmed, the import replaces the entire vault on the destination device. If you’ve edited records on both devices, keep a backup of each first.

AI features are becoming more common. I will keep all AI features out of Hexa. A vault holds account details and passwords, and security comes first.

## Small by building native interfaces

The Windows app uses Rust and GPUI Kit, and the Android app uses Kotlin and Jetpack Compose. Both share a Rust core for encryption and storage. This keeps runtime dependencies down and lets both apps read and write the same backup format.

## Simple by focusing on saving and finding passwords

Most of the time, I open the vault to add or edit a record or look one up. I built the interface and features around those tasks. Passwords are hidden by default, and you can reveal or copy them when needed. You can lock the vault when you’re done, and it also locks itself after a period of inactivity.

Hexa’s source code is available under the MIT license. [Source on GitHub](https://github.com/enilu/hexa) · [Website](https://hexa.microapp.store/) · [Download Hexa](https://hexa.microapp.store/download/)
