# Set Up Your Laptop

About 30 minutes. Pick your path below, run **one** setup script, then do the steps under **After the script**. Stuck? Follow [How to Ask Questions](asking-questions.md).

## 1. Pick your path

### Ubuntu (recommended)

We recommend Ubuntu on Windows laptops. It is what most servers run, and everything just works.

1. Install **Ubuntu 24.04 LTS** with the [official guide](https://ubuntu.com/tutorials/install-ubuntu-desktop). Make the USB stick with [balenaEtcher](https://etcher.balena.io/).
2. If the laptop has files you need, choose **Install Ubuntu alongside Windows**.
3. Open a terminal with **Ctrl + Alt + T**.
4. Run the setup script in section 2.
5. When it finishes, log out and log back in once.

### Windows with WSL

WSL runs Ubuntu inside Windows. You keep Windows and still get the Linux tools.

1. Open the Start menu, type **PowerShell**, right-click it and choose **Run as administrator**.
2. Run `wsl --install -d Ubuntu-24.04`, then restart your laptop.
3. Open **Ubuntu** from the Start menu. Create a username and password you can type easily. You will need the password often.
4. Run the setup script in section 2 inside the Ubuntu window. If Windows warns you about pasting many lines, choose **Paste anyway**.
5. Install [VS Code](https://code.visualstudio.com/) on Windows and add its **WSL** extension. From the Ubuntu window, open a project with `code .` ([guide](https://code.visualstudio.com/docs/remote/wsl)).
6. Keep your projects in Ubuntu, for example `~/projects`, not on `C:`. It is much faster.
7. Docker is only needed later. When you need it, install [Docker Desktop](https://docs.docker.com/desktop/features/wsl/) and turn on WSL integration.

More detail: [Microsoft's WSL guide](https://learn.microsoft.com/en-us/windows/wsl/install)

### Mac

Open **Terminal** and run these one at a time. Replace the name and email with yours. Use the email on your GitHub account.

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
brew install git node
curl -fsSL https://antigravity.google/cli/install.sh | bash
curl -fsSL https://chatgpt.com/codex/install.sh | sh
curl -fsSL https://opencode.ai/install | bash
git config --global user.name "Your Full Name"
git config --global user.email "you@example.com"
ssh-keygen -t ed25519 -C "you@example.com"
cat ~/.ssh/id_ed25519.pub
```

Then install [VS Code](https://code.visualstudio.com/) and skip to **After the script**.

## 2. The setup script (Ubuntu and WSL)

Copy the whole block, paste it into the terminal and press **Enter**. The first line saves the script as `~/ai-builder-setup.sh` and the last line runs it. It asks for your name, your email and your Ubuntu password. It installs Git, Node.js, your three free AI coding tools (Antigravity, Codex and OpenCode), VS Code and Docker, sets up Git and creates your SSH key. At the end it prints a checklist and your SSH key.

```bash
cat > ~/ai-builder-setup.sh <<'SETUP'
echo ""
echo "AI Builder laptop setup. This takes about 10 minutes."
[ -z "${FULL_NAME:-}" ] && read -rp "Your full name: " FULL_NAME </dev/tty
[ -z "${WORK_EMAIL:-}" ] && read -rp "Your email (the one on your GitHub account): " WORK_EMAIL </dev/tty

echo "Step 1 of 6: updating Ubuntu"
sudo apt-get update -y && sudo apt-get upgrade -y

echo "Step 2 of 6: installing basic tools"
sudo apt-get install -y git curl wget unzip zip build-essential ca-certificates jq ripgrep

echo "Step 3 of 6: installing Node.js"
export NVM_DIR="$HOME/.nvm"
[ -d "$NVM_DIR" ] || curl -fsSL https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.7/install.sh | bash
. "$NVM_DIR/nvm.sh"
nvm install --lts
nvm alias default 'lts/*'

echo "Step 4 of 6: installing your AI coding tools"
curl -fsSL https://antigravity.google/cli/install.sh | bash
curl -fsSL https://chatgpt.com/codex/install.sh | sh
curl -fsSL https://opencode.ai/install | bash
grep -q '.local/bin' ~/.bashrc || echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
export PATH="$HOME/.local/bin:$HOME/.opencode/bin:$PATH"

echo "Step 5 of 6: setting up Git and your SSH key"
git config --global user.name "$FULL_NAME"
git config --global user.email "$WORK_EMAIL"
git config --global init.defaultBranch main
git config --global pull.rebase false
mkdir -p ~/.ssh && chmod 700 ~/.ssh
[ -f ~/.ssh/id_ed25519 ] || ssh-keygen -t ed25519 -C "$WORK_EMAIL" -f ~/.ssh/id_ed25519 -N ""

echo "Step 6 of 6: installing VS Code and Docker"
if grep -qi microsoft /proc/version; then
  echo "You are on Windows (WSL). Install VS Code and Docker Desktop on Windows, as the setup page says."
else
  command -v snap >/dev/null && sudo snap install code --classic
  if [ -z "${SKIP_DOCKER:-}" ] && ! command -v docker >/dev/null; then
    curl -fsSL https://get.docker.com | sudo sh
    sudo usermod -aG docker "$USER"
  fi
fi

echo ""
echo "Check that everything installed:"
echo "  Git:          $(git --version 2>/dev/null || echo MISSING)"
echo "  Node.js:      $(node --version 2>/dev/null || echo MISSING)"
echo "  Antigravity:  $(agy --version 2>/dev/null | head -1 || echo MISSING)"
echo "  Codex:        $(codex --version 2>/dev/null || echo MISSING)"
echo "  OpenCode:     $(opencode --version 2>/dev/null || echo MISSING)"
echo ""
echo "Your SSH key. Copy the whole line below and add it to GitHub under Settings, SSH and GPG keys:"
echo ""
cat ~/.ssh/id_ed25519.pub
echo ""
echo "Done. Close this window and open a new terminal."
SETUP
bash ~/ai-builder-setup.sh
```

## 3. After the script

1. **Add your SSH key to GitHub.** Log in to GitHub, open **Settings**, then **SSH and GPG keys**, then **New SSH key**. Paste the line the script printed (it starts with `ssh-ed25519`) and name it "Laptop".
2. **Test the connection.** Run `ssh -T git@github.com`. You should see a welcome message with your username.
3. **Sign in to your AI tools.** All of them are free. Open a new terminal first.
   - **Antigravity (your main tool):** run `agy` and follow the sign-in prompt with your Google account. You can also install the [Antigravity app or its VS Code extension](https://antigravity.google/download).
   - **Codex (backup):** run `codex`, choose **Sign in with ChatGPT**, and use a free ChatGPT account.
   - **OpenCode (second backup):** run `opencode`, type `/connect`, choose **OpenCode Zen**, then pick a free model with `/models`.
   - **GitHub Copilot Free:** in VS Code, open the Copilot chat and sign in with your free GitHub account.
4. **Save a screenshot of the checklist.** You add it to your Week 1 submission.

Free AI plans may keep what you send them. Use these tools only on your own learning projects, never on work or client code.

## If something goes wrong

**"command not found" for agy, codex or opencode**

Open a new terminal window, or run `source ~/.bashrc`.

**My AI tool says I reached my limit**

Free plans have limits that reset after a few hours or a day. Switch to one of your other tools and keep working. Your `AGENTS.md` file works in all of them.

**"Permission denied (publickey)" when testing GitHub**

Your key is not on GitHub yet, or you pasted only part of it. Run `cat ~/.ssh/id_ed25519.pub` and add the whole line again.

**"permission denied" when running docker**

Log out of Ubuntu and log back in once. The script added you to the docker group, and that needs a fresh login.

**A step failed with a red error**

Run `bash ~/ai-builder-setup.sh` again. It skips what is already installed. If it fails again, ask your AI tool about the exact error, then follow [How to Ask Questions](asking-questions.md).
