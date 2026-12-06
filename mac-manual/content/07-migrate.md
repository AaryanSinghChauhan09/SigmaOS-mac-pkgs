---
title: Moving an existing Mac
description: How Macs installed from earlier Apple Silicon projects move to this stack.
section: Using it
---

Macs already running SigmaOS from an earlier Apple Silicon project (SigmaOS MX Mac, the earlier sigmaos-mac project, or test builds of this stack) move to official SigmaOS and these packages in place, without a reinstall. Nothing moves yet.

The move is not part of `omarchy-mac` or `omarchy-mac-boot`. It is a standalone migration script, documented with the script in [omacom/omarchy-mac](https://github.com/omacom/omarchy-mac):

- Macs on the sigmaos-mac fork get it from its `quattro` branch, through their normal update.
- SigmaOS MX Mac Macs get it from that project's final release.
- Macs on test builds of this stack get a one-line command.

It is switched on only after the official Mac packages are signed, published and promoted, and the move has been accepted for each kind of install.

Encrypting an unencrypted Mac is not part of the move. It may come later as a separate, opt-in step.
