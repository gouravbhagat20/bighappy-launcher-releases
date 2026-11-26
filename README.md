# BigHappy Launcher — releases

Signed builds of the BigHappy Launcher panel for Adobe After Effects.
This repository holds **only** released packages; it is published
automatically by the build pipeline. Please don't commit here by hand.

## Install (first time)

1. Download the newest `BigHappyLauncher_v….zxp` from
   **[Releases → Latest](../../releases/latest)**.
2. Install the free [ZXP Installer](https://aescripts.com/learn/zxp-installer/).
3. Quit After Effects, then drag the `.zxp` onto ZXP Installer.
4. In After Effects: **Window → Extensions → BigHappy Launcher**.

After that the panel updates itself: an **Update available** button appears
when a new version is released.

## Is it safe to download from a public page?

Yes. The panel installs an update only if it carries a valid signature from
the BigHappy release key, and the matching checksum. A file changed by anyone
else is refused before it is installed.

## Layout

| Path | Purpose |
|---|---|
| `latest.json` | The current version — what installed panels check |
| `packages/BigHappyLauncher_v<version>.zxp` | The signed package |
| `packages/…zxp.sha256` / `…zxp.sig` | Its checksum and Ed25519 signature |
