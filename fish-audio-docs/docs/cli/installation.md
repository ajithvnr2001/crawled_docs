---
url: https://docs.fish.audio/cli/installation/
title: Install and update the CLI - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-15T03:55:06.734676+00:00
---

# Install and update the CLI - Fish Audio

> Source: https://docs.fish.audio/cli/installation/

## On this page

Back to top

  * Package managers
    * Homebrew
    * APT
  * Pin a release
  * Update
  * Uninstall



Get Started

# Install and update the CLI

Copy pageCopy page

Choose an installer, pin a release for CI, and remove the CLI from macOS, Linux, or Windows.

Copy pageCopy page

The [quickstart](https://docs.fish.audio/cli/quickstart) installs the latest stable release. The installers select the archive for your machine and verify its SHA-256 checksum. You can also [download the release files](https://github.com/fishaudio/fish-audio-cli/releases/latest) directly.

Platform| Supported targets  
---|---  
macOS| Apple silicon and Intel  
Linux with glibc, including WSL| ARM64 and x86-64  
Windows with PowerShell 5.1 or later| x64  
  
On Linux, check your architecture with `uname -m` and your glibc version with `getconf GNU_LIBC_VERSION`. The 0.1.2 binaries require glibc 2.34 or later on x86-64 (amd64) and 2.39 or later on ARM64 (aarch64). This applies to the installer, Homebrew, and APT.

## Package managers

Choose one installation method to avoid multiple copies of `fa` on your PATH.

### Homebrew

On macOS or Linux, install from the [Fish Audio tap](https://github.com/fishaudio/homebrew-tap).
    
    
    brew install fishaudio/tap/fishaudio
    fa --version
    

### APT

On Debian or Ubuntu with `curl` and `sudo` installed, run this once to add the [signed Fish Audio repository](https://github.com/fishaudio/apt). It verifies the signing key and limits its use to this repository.
    
    
    (
      set -e
      key=$(mktemp)
      trap 'rm -f "$key"' EXIT
      curl -fsSL https://fishaudio.github.io/apt/fishaudio.gpg -o "$key"
      echo "0c9de7ed07d9f868b5c90f1e6a19a285fa9f34eee982ac5119380833259b8644  $key" | sha256sum -c -
      sudo install -Dm644 "$key" /etc/apt/keyrings/fishaudio.gpg
      echo 'deb [signed-by=/etc/apt/keyrings/fishaudio.gpg] https://fishaudio.github.io/apt stable main' | sudo tee /etc/apt/sources.list.d/fishaudio.list
      sudo apt update
      sudo apt install fishaudio
      fa --version
    )
    

## Pin a release

Run the download step in an empty directory. Review the script before running it. Replace `0.1.2` with the release you want.

macOS or Linux

Windows x64
    
    
    curl -fsSL https://fish.audio/install.sh -o install.sh
    sh install.sh --version 0.1.2
    export PATH="$HOME/.local/bin:$PATH"
    fa --version
    
    
    
    Invoke-WebRequest https://fish.audio/install.ps1 -OutFile install.ps1
    & .\install.ps1 -Version 0.1.2
    $env:Path = "$HOME\.local\bin;$env:Path"
    fa --version
    

The default directory is `~/.local/bin`. To change it, pass `--root DIR` or `-Root DIR` to the installer and add `DIR/bin` to your `PATH`.

## Update

For Homebrew, run `brew upgrade fishaudio/tap/fishaudio`. For APT, run `sudo apt update && sudo apt install --only-upgrade fishaudio`. For a script installation, check for updates first. Run `fa update` to review and install the new release.
    
    
    fa update --check
    fa update
    fa --version
    

## Uninstall

If you signed in, run `fa auth logout` first to revoke the device grant. If revocation fails, resolve the pending grant before removing the program. Keep any separately managed API keys in your secret manager. For Homebrew, run `brew uninstall fishaudio/tap/fishaudio`. For APT, run `sudo apt remove fishaudio`. For script installations, use the command below. If you used a custom installation root, add the same root option here.

macOS or Linux

Windows x64
    
    
    curl -fsSL https://fish.audio/install.sh | sh -s -- --uninstall
    
    
    
    & ([scriptblock]::Create((irm https://fish.audio/install.ps1))) -Uninstall
    

Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/cli/installation.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/cli/installation)

[Quickstart](https://docs.fish.audio/cli/quickstart)[Authentication and teams](https://docs.fish.audio/cli/authentication)
