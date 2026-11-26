# Tresor

**SSH keys in the chip. Env behind Touch ID.** A menu bar app for the Mac, a bit from Berlin.

- **SSH keys** are made inside the Mac's Secure Enclave and can never be copied out. Tresor is the SSH agent:
  `ssh` and `git` ask it, the chip asks for your finger.
- **Env values** (what you would put in a `.env` file) are locked to the chip and handed to a program only after
  your touch: `tresor run work api staging -- npm start`.

No account, no cloud, no network. macOS 15 or newer, Apple silicon.

![The menu bar panel](img/panel.png)

**[Download](https://github.com/nktrchk/tresor.public/releases/latest)** ·
[web page](https://nktrchk.github.io/tresor.public/) ·
[guide: concepts, use, cryptography, limits](GUIDE.md) · [install](INSTALL.md) · [security](SECURITY.md)

Open the download and it moves itself to Applications and sets itself up. Releases are signed with the Developer ID
of Ciao Apps LTD (team `K3888588J2`) and notarized by Apple.

This repository holds the releases, the guide and the web page. The code is not public for now.

Found a hole, or something that reads wrong? [Open an issue](https://github.com/nktrchk/tresor.public/issues) —
or, for something that puts people's secrets at risk, see [SECURITY.md](SECURITY.md).

© 2026 Ciao Apps LTD
