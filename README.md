# Hi, I'm Paul Doyle 👋

I build iOS apps and the build pipelines that ship them, plus home automation and self-hosting tools. I work with Grok and about 30 Grok Bot AI agents.

## What I build

### 📱 iOS builds of Ren'Py games
I turned Ren'Py visual novels into iPhone apps. Each repo has a GitHub Actions workflow that runs on a Mac runner, builds the game with the Ren'Py SDK and its iOS support (renios), and publishes an **unsigned IPA** on a GitHub Release. You install it by sideloading with eSign or a similar tool, which signs it on the phone. No Apple Developer account is needed. The pipeline also scales images and videos so each IPA stays under GitHub's 2 GB limit for release files.

- [apocalypse](https://github.com/crazyp83/apocalypse): iOS build pipeline for a Ren'Py game
- [battle_of_the_bulges](https://github.com/crazyp83/battle_of_the_bulges): iOS build pipeline for a Ren'Py game
- [Cockham_Superheroes](https://github.com/crazyp83/Cockham_Superheroes): iOS build pipeline for a Ren'Py game, including video re-encoding for iOS

### 🔁 AltStore / eSign source transformer
[esign-source](https://github.com/crazyp83/esign-source) is one source for all my unsigned iOS apps. A Python script and a GitHub Actions workflow read each app repo's GitHub Releases, find the newest IPA, and rebuild `esign.json` in the AltStore Classic source format that eSign reads. Add the source once and new versions show up on their own.

Source URL: `https://raw.githubusercontent.com/crazyp83/esign-source/main/esign.json`

### 📦 deb-to-ipa converter
A converter that takes a Debian (.deb) package and repackages it as an iOS .ipa for sideloading. It doesn't have a public repo yet.

### 📲 Stash4iOS
[Stash4iOS](https://github.com/crazyp83/Stash4iOS) is a native Swift iOS client for a self-hosted [Stash](https://github.com/stashapp/stash) media server. GitHub Actions builds the simulator, runs tests against a disposable Stash server, builds the unsigned IPA, and publishes it as a release.

### 🏠 Home automation and self-hosting
I run a TrueNAS homelab and home automation, managed day to day by a team of about 30 Grok Bot AI agents.

- [ool-reverse-engineering](https://github.com/crazyp83/ool-reverse-engineering): an unofficial Home Assistant integration, with protocol research, for a smart lighting system

### 🖥️ Classic Mac OS 9
I also keep forks of community projects that bring modern hardware support (USB 2.0, Bluetooth, AirPort, SATA, FireWire) to classic Mac OS 9 on PowerPC G4 machines.

## Built with
Swift / SwiftUI · Python · Ren'Py · GitHub Actions · Grok

[eSign source](https://raw.githubusercontent.com/crazyp83/esign-source/main/esign.json) · [All repositories](https://github.com/crazyp83?tab=repositories)
