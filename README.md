# czx installer

Installs czx on an Apple Silicon Mac. Paste this into Terminal:

```
/bin/bash -c "$(curl -fsSL https://github.com/jonjam777/czx-install/releases/latest/download/install-czx.sh)"
```

It installs the Xcode Command Line Tools, Node 25.2.1, the Temporal CLI 1.10.1,
Homebrew, Forgejo and the GitHub CLI, signs you in to GitHub, clones the czx
source (private: you need access to it), and creates `~/.czx`. It starts nothing.

- Preview without changing anything: add `--dry-run` (download the script first).
- Each release carries `install-czx.sh.sha256`; the script itself pins the
  SHA-256 of every toolchain it downloads.

This repository holds only the installer releases. They are published from the
czx source by `publish-installer.sh`.
