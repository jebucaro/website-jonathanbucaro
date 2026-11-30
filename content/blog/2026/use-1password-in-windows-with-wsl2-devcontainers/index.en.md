---
title: 'Use 1Password in Windows with WSL2 Dev Containers'
slug: 'use-1password-in-windows-with-wsl2-dev-containers'
date: 2026-01-15T06:57:56-06:00
lastmod: 2026-11-20T12:00:00-06:00
description: 'How to sign Git commits with the 1Password SSH agent from Windows, WSL2, and VS Code Dev Containers.'
draft: false
tags: [windows, wsl]
image: 'images/cover.png'
---

Docker Desktop is free only for personal use, education, non-commercial open source, and small businesses. As a contractor, my work didn't always fit those cases. So I installed Docker directly in the WSL distro and moved all my development into Dev Containers inside WSL2. That also kept my code isolated from the Windows side.

The problem was signing commits. I use the 1Password SSH agent on Windows with Windows Hello. The setup I found points `.gitconfig` at `op-ssh-sign.exe` through `/mnt/c/` or through interop. That works only in WSL itself. Inside a container the path doesn't exist, and containers can't see Windows mounts or named pipes.

The fix is a small bridge. `socat` and `npiperelay` expose the Windows 1Password agent as a Unix socket in WSL. The containers use that socket. With this setup you get:

- Biometric signing with Windows Hello for GitHub, GitLab, or Azure DevOps.
- No private keys in `~/.ssh/` on Linux.
- Only the key you choose exposed by the agent.
- One signing key that works the same in WSL and in any Dev Container.

If you work only in WSL, 1Password's own {{< extlink href="https://developer.1password.com/docs/ssh/integrations/wsl/" >}}WSL integration{{< /extlink >}} is simpler. It relies on Windows interop. Containers don't have interop, so this guide builds the bridge.

{{< figure-dynamic
    light-src="images/1password-ssh-agent-architecture-light.svg"
    dark-src="images/1password-ssh-agent-architecture-dark.svg"
    alt="1Password SSH agent system architecture"
    title="System architecture" >}}

## Setup

### Prerequisites

- Git in WSL, with your {{< extlink href="https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup" >}}global user name and email{{< /extlink >}} configured.
- 1Password 8 or later for Windows, with Windows Hello configured.
- WSL 2 with `systemd` enabled. If you installed Ubuntu via `wsl --install`, systemd is enabled by default. Otherwise, follow the {{< extlink href="https://learn.microsoft.com/en-us/windows/wsl/systemd" >}}official documentation{{< /extlink >}}.
- `npiperelay`, from the {{< extlink href="https://github.com/albertony/npiperelay" >}}albertony/npiperelay{{< /extlink >}} fork, which keeps the original project built and patched. In PowerShell, run `winget install albertony.npiperelay --source winget` to install it. The service file in Step 2 points to the install path, so the folder does not need to be on your `%PATH%`.

### Step 1: configure the Windows host

In 1Password, go to **Settings > Developer** and check **Use the 1Password SSH agent**. The official {{< extlink href="https://developer.1password.com/docs/ssh/get-started/" >}}1Password guide{{< /extlink >}} covers this step. Then go to **Settings > General** and check **Keep 1Password in the notification area**. The agent then keeps running when you close the window.

Windows ships its own OpenSSH agent. It competes with 1Password for the `\\.\pipe\openssh-ssh-agent` pipe. If the `ssh-agent` service exists, run these commands in an administrator PowerShell to stop and disable it. If the service doesn't exist, skip them:

```powershell
Stop-Service ssh-agent
Set-Service ssh-agent -StartupType Disabled
```

Anything that can reach the agent can ask it to sign, so expose as little as possible. Create an SSH key in 1Password for signing only, in a vault for development only. Then tell the agent to offer only that key. Create `%LOCALAPPDATA%\1Password\config\ssh\agent.toml`:

```toml
[[ssh-keys]]
item = "Git Signing Key"
vault = "Dev"
```

Once this file exists the agent offers only the keys it lists. Lock and unlock 1Password to reload the file. The {{< extlink href="https://developer.1password.com/docs/ssh/agent/config/" >}}agent config docs{{< /extlink >}} cover the full syntax.

1Password sees every request through the bridge as coming from `npiperelay.exe`. One approval therefore covers everything in WSL that uses the socket until the session ends. If you accept a Windows Hello prompt on each commit, choose the per-request approval option under **Settings > Developer**. Never select **Approve for all applications** on a prompt. The {{< extlink href="https://developer.1password.com/docs/ssh/agent/security/" >}}agent security docs{{< /extlink >}} describe the options.

In Windows PowerShell, verify that the agent works:

```powershell
ssh-add -l
```

You should see only your signing key.

### Step 2: create the WSL bridge

Install `socat` in WSL to handle the socket relay:

```bash
sudo apt update && sudo apt install socat -y
```

Create the local user directory for systemd services if it doesn't already exist:

```bash
mkdir -p ~/.config/systemd/user/
```

Create the service file that starts the bridge whenever you log into WSL. Replace `[username]` with your actual Windows username:

```bash
cat <<EOT > ~/.config/systemd/user/1password-ssh-agent.service
[Unit]
Description=Bridge 1Password SSH Agent from Windows

[Service]
Type=simple
ExecStart=/usr/bin/socat -d -d UNIX-LISTEN:%t/1password-agent.sock,fork,mode=600,unlink-early EXEC:"/mnt/c/Users/[username]/AppData/Local/Microsoft/WinGet/Packages/albertony.npiperelay_Microsoft.Winget.Source_8wekyb3d8bbwe/npiperelay.exe -ei -s //./pipe/openssh-ssh-agent",nofork
ExecStopPost=-/usr/bin/rm -f %t/1password-agent.sock
Restart=always

[Install]
WantedBy=default.target
EOT
```

`%t` is your runtime directory (`/run/user/<uid>`), which only your user can use. `mode=600` limits the socket to you, and `unlink-early` removes a leftover socket so the service restarts cleanly.

Reload systemd. Then enable and start the bridge:

```bash
systemctl --user daemon-reload
systemctl --user enable --now 1password-ssh-agent.service
```

Confirm the bridge created the socket. The listing should start with `srw-------`:

```bash
ls -la "$XDG_RUNTIME_DIR/1password-agent.sock"
```

To let `ssh-add` and Git find the bridge, set `SSH_AUTH_SOCK` in your shell profile. If you use Zsh, replace `~/.bashrc` with `~/.zshrc` in the command. The command appends the line only if it isn't there yet:

```bash
grep -qxF 'export SSH_AUTH_SOCK="$XDG_RUNTIME_DIR/1password-agent.sock"' ~/.bashrc || echo 'export SSH_AUTH_SOCK="$XDG_RUNTIME_DIR/1password-agent.sock"' >> ~/.bashrc
```

Reload your profile with `source ~/.bashrc` or `source ~/.zshrc`. Then check that WSL sees the same key as PowerShell:

```bash
ssh-add -l
```

### Step 3: configure Git signing and verification

To sign, Git needs a signing key that matches what 1Password provides. To verify signatures locally, not just on GitHub, you also need an "Allowed Signers" file.

Run `ssh-add -L` in WSL and copy the public key string, for example `ssh-ed25519 AAA...`. Signing works only if Git uses this same key:

```bash
git config --global gpg.format ssh
git config --global user.signingkey "YOUR_SSH_ED25519_PUBLIC_KEY_STRING"
git config --global commit.gpgsign true
```

Create the allowed signers file so Git can verify your own signatures locally. Replace the key with your own:

```bash
mkdir -p ~/.ssh && chmod 700 ~/.ssh
echo "$(git config --global user.email) YOUR_SSH_ED25519_PUBLIC_KEY_STRING" >> ~/.ssh/allowed_signers
git config --global gpg.ssh.allowedSignersFile ~/.ssh/allowed_signers
```

Add the same public key to GitHub as a **Signing Key**. It's a separate entry from an Authentication Key, even for the same key. If you want GitHub to reject unsigned commits, add a ruleset or branch protection that requires signed commits.

You don't need a `~/.ssh/config` for this. Don't turn on `ForwardAgent`, because it lets every server you connect to use your agent while you're connected. If you need it for a server you trust, enable it for that host only.

Signing on Windows itself is a separate setup. In the 1Password app, open the key, choose **Configure Commit Signing**, and paste the snippet into your Windows `.gitconfig`.

### Step 4: use it in a Dev Container

The Dev Containers extension forwards your SSH agent into the container and copies your `.gitconfig` on startup. You don't need to mount the socket. The extension forwards whatever `SSH_AUTH_SOCK` points to in the VS Code server running in WSL. Check these three things:

- Open your project from WSL (`code .` from a WSL terminal), not from a Windows path.
- The bridge must be running before you open the container. If you just added `SSH_AUTH_SOCK` to your profile, close VS Code and open it again.
- The container needs `openssh-client`, because Git signs with `ssh-keygen`, and `ssh-add` lets you check the agent. Most Dev Container images include it. If yours doesn't, add `RUN apt-get update && apt-get install -y openssh-client` to the Dockerfile.

Your copied `.gitconfig` points `gpg.ssh.allowedSignersFile` at the full WSL path of `~/.ssh/allowed_signers`. Your shell expanded `~` in Step 3. That path doesn't exist in the container. Signing still works, but `git log --show-signature` can't verify signatures.

You could bind-mount the file. Then the container won't start for anyone who doesn't have it, such as a contributor or GitHub Codespaces. The mount target also depends on the container user. Instead, rebuild the file inside the container from the config that VS Code already copied. Save this script as `.devcontainer/allowed-signers.sh`:

```sh
#!/bin/sh
set -eu

[ "$(git config --global gpg.format || true)" = ssh ] || exit 0
key="$(git config --global user.signingkey || true)"
key="${key#key::}"
case "$key" in "~/"*) key="$HOME/${key#\~/}" ;; esac
if [ -f "$key" ]; then key="$(cat "$key" 2>/dev/null)" || exit 0; fi
case "$key" in ssh-* | ecdsa-* | sk-*) ;; *) exit 0 ;; esac
email="$(git config --global user.email)" || exit 0
nl='
'
case "$email$key" in *"$nl"*) exit 0 ;; esac

file="$HOME/.ssh/allowed_signers"
mkdir -p "$HOME/.ssh"
rm -f "$file"
printf '%s %s\n' "$email" "$key" >"$file"
git config --global gpg.ssh.allowedSignersFile "$file"
```

Run it every time VS Code attaches, after it copies your `.gitconfig`:

```jsonc
{
    "postAttachCommand": "sh .devcontainer/allowed-signers.sh",
}
```

The script does nothing unless Git signs with an SSH key, so contributors and Codespaces never notice it. The file it writes trusts only your own signing key. That is all you need to verify your commits.

Inside the container, run `ssh-add -l`. You should see the same key as in WSL. If VS Code connects before the bridge is up, run `loginctl enable-linger $USER` in WSL so your systemd user services start with WSL.

Anything running inside a container that gets the agent can ask it to sign, so only use this with containers you trust.

## How it works

{{< figure-dynamic
    light-src="images/1password-ssh-authentication-flow-light.svg"
    dark-src="images/1password-ssh-authentication-flow-dark.svg"
    alt="1Password SSH agent authentication flow"
    title="Authentication flow" >}}

## Check that it works

Create a commit, approve it with Windows Hello if 1Password asks, and run:

```bash
git log --show-signature
```

{{< gallery caption="Signed commit" >}}
{{< gallery-image src="images/1password-access-requested.webp" alt="1Password will ask to allow the use of the ssh key" >}}
{{< gallery-image src="images/windows-hello.webp" alt="Authorize with Windows Hello" >}}
{{< /gallery >}}

{{< gallery caption="Verifying results" >}}
{{< gallery-image src="images/git-signature-verification-inside-dev-container.webp" alt="Example of good SSH signature" >}}
{{< /gallery >}}

You should see: `Good "git" signature for [email] with ED25519 key ...`

---

Photo by {{< extlink href="https://unsplash.com/@cos592?utm_source=unsplash&utm_medium=referral&utm_content=creditCopyText" >}}Cosmin Andrei Buzamat{{< /extlink >}} on {{< extlink href="https://unsplash.com/photos/stacked-colorful-shipping-containers-with-a-blue-crane-ZH-R-3DgVK8?utm_source=unsplash&utm_medium=referral&utm_content=creditCopyText" >}}Unsplash{{< /extlink >}}

Inspired by {{< extlink href="https://xebia.com/blog/elevate-your-git-security-signing-github-commits-with-1password-in-windows-wsl-and-containers/" >}}Marius Boden's article Elevate Your Git Security: Signing GitHub Commits with 1Password in Windows WSL and Containers{{< /extlink >}} on {{< extlink href="https://xebia.com/blog/" >}}Xebia{{< /extlink >}}
