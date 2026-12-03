# Set up Windows for the Ubuntu dev box

Windows runs VS Code and Windows Terminal. Ubuntu on WSL 2 runs the development tools, project files, and Bash prompt.

## 1. Install Ubuntu on WSL 2

If you already have Ubuntu in WSL, skip the install and check its version below. For a fresh setup, open PowerShell **as Administrator** and run:

```powershell
wsl --install -d Ubuntu
```

Restart Windows if prompted. Open **Ubuntu** from the Start menu and create your Linux username and password when prompted. You'll use that password for `sudo` in Ubuntu. [Microsoft WSL installation guide](https://learn.microsoft.com/en-us/windows/wsl/install)

In PowerShell, update WSL and check that Ubuntu shows **2** in the VERSION column:

```powershell
wsl --update
wsl --list --verbose
```

If Ubuntu shows **1**, run the following. If your distribution has a different name, substitute the exact NAME shown by the list command. Use the same name for later `wsl -d` commands. [WSL command reference](https://learn.microsoft.com/en-us/windows/wsl/basic-commands)

```powershell
wsl --set-version Ubuntu 2
```

## 2. Install VS Code and the WSL extension

In regular PowerShell, install VS Code if needed. [VS Code on Windows](https://code.visualstudio.com/docs/setup/windows)

```powershell
winget install --id Microsoft.VisualStudioCode --exact --source winget
```

Open a fresh PowerShell window so it picks up the updated PATH. Install the WSL extension and open Ubuntu in its Linux home directory. [VS Code WSL setup](https://code.visualstudio.com/docs/remote/wsl)

```powershell
code --install-extension ms-vscode-remote.remote-wsl
wsl -d Ubuntu --cd '~'
```

If `code` is unavailable, open VS Code from Start and install **WSL** by **Microsoft** from the Extensions view.

## 3. Run the Ubuntu setup

Run the following in the **Ubuntu Bash shell**. If you already have a checkout that contains the `--wsl` flag, use that checkout and skip the clone.

```bash
sudo apt-get update
sudo apt-get install -y git
mkdir -p ~/src
cd ~/src
git clone https://github.com/numbfrank/ubuntu-build.git
cd ubuntu-build
sudo bash setup-all.sh --wsl --dry-run
```

The preview should show the WSL profile and your Linux username. If you cloned from GitHub, confirm `bash setup-all.sh --help` lists `--wsl`. Use your updated checkout if the GitHub branch does not yet contain that flag. From the checkout, apply the setup and open it in VS Code:

```bash
sudo bash setup-all.sh --wsl && code .
```

VS Code installs its server on the first connection. Look for **WSL: Ubuntu** in the lower-left corner. If `code .` is unavailable in Ubuntu, use **WSL: Connect to WSL using Distro** from the Windows VS Code Command Palette and open your Linux project folder. [VS Code WSL connection guide](https://code.visualstudio.com/docs/remote/wsl)

Open a new Ubuntu tab or a new Bash terminal in the connected VS Code window. Confirm the aliases and Starship are available:

```bash
alias gs ll
starship --version
```

## Optional terminal font for Starship

The Ubuntu setup enables Starship in `~/.bashrc`. Starship uses its defaults unless you supply `~/.config/starship.toml`. If prompt symbols appear as boxes, select **Cascadia Code NF** or another Nerd Font available on Windows.

- In Windows Terminal, open **Settings → Profiles → Ubuntu → Appearance → Font face**. [Windows Terminal font settings](https://learn.microsoft.com/en-us/windows/terminal/tutorials/custom-prompt-setup)
- In VS Code, set **Terminal › Integrated: Font Family** in your User settings to the same font. [VS Code terminal appearance](https://code.visualstudio.com/docs/terminal/appearance)

## Optional Docker Desktop

If you need containers, install Docker Desktop from PowerShell. If Ubuntu already has its own Docker Engine or CLI, review Docker's migration guidance before enabling integration. [Docker Desktop WSL guide](https://docs.docker.com/desktop/features/wsl/)

```powershell
winget install --id Docker.DockerDesktop --exact --source winget
```

Start Docker Desktop. In **Settings → General**, use the **WSL 2 based engine**. Then open **Settings → Resources → WSL Integration**, enable your Ubuntu distribution, and apply the changes. In Ubuntu, verify access:

```bash
docker version
docker compose version
```
