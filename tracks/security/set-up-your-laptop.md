# Set Up Your Laptop

About 45 minutes. Pick your path below, run **one** setup script, then do the steps under **After the script**. Stuck? Follow [How to Ask Questions](how-to-ask-questions.md).

## 1. Pick your path

### Ubuntu (recommended)

We recommend Ubuntu on Windows laptops. Most security tools are built for Linux, and everything just works.

1. Install **Ubuntu 24.04 LTS** with the [official guide](https://ubuntu.com/tutorials/install-ubuntu-desktop). Make the USB stick with [balenaEtcher](https://etcher.balena.io/).
2. If the laptop has files you need, choose **Install Ubuntu alongside Windows**.
3. Open a terminal with **Ctrl + Alt + T**.
4. Run the setup script in section 2.
5. When it finishes, log out and log back in once.

### Windows with WSL

WSL runs Ubuntu inside Windows. You keep Windows and still get the Linux tools.

1. Open the Start menu, type **PowerShell**, right-click it and choose **Run as administrator**.
2. Run `wsl --install -d Ubuntu-24.04`, then restart your laptop.
3. Open **Ubuntu** from the Start menu. Create a username and password you can type easily.
4. Install [Docker Desktop](https://docs.docker.com/desktop/features/wsl/) on Windows and turn on WSL integration. Your practice labs run in Docker.
5. Run the setup script in section 2 inside the Ubuntu window. If Windows warns you about pasting many lines, choose **Paste anyway**.
6. Install [VS Code](https://code.visualstudio.com/) and [Burp Suite Community](https://portswigger.net/burp/communitydownload) on Windows. Add the VS Code **WSL** extension.
7. Keep your work in Ubuntu, for example `~/projects`, not on `C:`.

More detail: [Microsoft's WSL guide](https://learn.microsoft.com/en-us/windows/wsl/install)

### Mac

Install [Docker Desktop](https://docs.docker.com/desktop/setup/install/mac-install/) first. Then open **Terminal** and run these one at a time. Replace the name and email with the ones you use on GitHub.

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
brew install git node nmap sqlmap semgrep gitleaks
brew install --cask burp-suite zap
curl -fsSL https://antigravity.google/cli/install.sh | bash
curl -fsSL https://chatgpt.com/codex/install.sh | sh
curl -fsSL https://opencode.ai/install | bash
docker pull bkimminich/juice-shop
git config --global user.name "Your Full Name"
git config --global user.email "you@example.com"
ssh-keygen -t ed25519 -C "you@example.com"
cat ~/.ssh/id_ed25519.pub
```

Then install [VS Code](https://code.visualstudio.com/) and skip to **After the script**. Burp is already installed, so skip step 3 there.

## 2. The setup script (Ubuntu and WSL)

Copy the whole block, paste it into the terminal and press **Enter**. It asks for your name, the email you use on GitHub and your Ubuntu password. It installs Git, Node.js, your three free AI tools, Docker, Nmap, sqlmap, Semgrep, Gitleaks and ZAP. It downloads the Juice Shop lab, sets up Git and creates your SSH key. At the end it prints a checklist and your SSH key.

```bash
cat > ~/security-setup.sh <<'SETUP'
echo ""
echo "Security laptop setup. This takes about 15 minutes."
[ -z "${FULL_NAME:-}" ] && read -rp "Your full name: " FULL_NAME </dev/tty
[ -z "${GIT_EMAIL:-}" ] && read -rp "The email you use on GitHub: " GIT_EMAIL </dev/tty

echo "Step 1 of 7: updating Ubuntu"
sudo apt-get update -y && sudo apt-get upgrade -y

echo "Step 2 of 7: installing basic and security tools"
sudo apt-get install -y git curl wget unzip zip build-essential ca-certificates jq ripgrep nmap sqlmap pipx
pipx ensurepath
pipx install semgrep

echo "Step 3 of 7: installing Node.js"
export NVM_DIR="$HOME/.nvm"
[ -d "$NVM_DIR" ] || curl -fsSL https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.7/install.sh | bash
. "$NVM_DIR/nvm.sh"
nvm install --lts
nvm alias default 'lts/*'

echo "Step 4 of 7: installing your AI tools"
curl -fsSL https://antigravity.google/cli/install.sh | bash
curl -fsSL https://chatgpt.com/codex/install.sh | sh
curl -fsSL https://opencode.ai/install | bash
grep -q '.local/bin' ~/.bashrc || echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
export PATH="$HOME/.local/bin:$HOME/.opencode/bin:$PATH"

echo "Step 5 of 7: setting up Git and your SSH key"
git config --global user.name "$FULL_NAME"
git config --global user.email "$GIT_EMAIL"
git config --global init.defaultBranch main
git config --global pull.rebase false
mkdir -p ~/.ssh && chmod 700 ~/.ssh
[ -f ~/.ssh/id_ed25519 ] || ssh-keygen -t ed25519 -C "$GIT_EMAIL" -f ~/.ssh/id_ed25519 -N ""

echo "Step 6 of 7: installing Docker, VS Code and ZAP"
if grep -qi microsoft /proc/version; then
  echo "You are on Windows (WSL). Use Docker Desktop, VS Code and Burp on Windows, as the setup page says."
else
  command -v snap >/dev/null && sudo snap install code --classic
  command -v snap >/dev/null && sudo snap install zaproxy --classic
  if ! command -v docker >/dev/null; then
    curl -fsSL https://get.docker.com | sudo sh
    sudo usermod -aG docker "$USER"
  fi
fi

echo "Step 7 of 7: downloading your practice lab and Gitleaks"
sudo docker pull bkimminich/juice-shop || docker pull bkimminich/juice-shop
sudo docker pull zricethezav/gitleaks || docker pull zricethezav/gitleaks

echo ""
echo "Check that everything installed:"
echo "  Git:          $(git --version 2>/dev/null || echo MISSING)"
echo "  Node.js:      $(node --version 2>/dev/null || echo MISSING)"
echo "  Antigravity:  $(agy --version 2>/dev/null | head -1 || echo MISSING)"
echo "  Codex:        $(codex --version 2>/dev/null || echo MISSING)"
echo "  OpenCode:     $(opencode --version 2>/dev/null || echo MISSING)"
echo "  Nmap:         $(nmap --version 2>/dev/null | head -1 || echo MISSING)"
echo "  Semgrep:      $(~/.local/bin/semgrep --version 2>/dev/null || echo MISSING)"
echo "  Docker:       $(docker --version 2>/dev/null || echo MISSING)"
echo ""
echo "Your SSH key. Copy the whole line below and add it to GitHub under Settings, SSH and GPG keys:"
echo ""
cat ~/.ssh/id_ed25519.pub
echo ""
echo "Done. Log out and log back in once, then open a new terminal."
SETUP
bash ~/security-setup.sh
```

## 3. After the script

1. **Add your SSH key to GitHub.** Log in to GitHub, open **Settings**, then **SSH and GPG keys**, then **New SSH key**. Paste the line the script printed (it starts with `ssh-ed25519`) and name it "Laptop".
2. **Test the connection.** Run `ssh -T git@github.com`. You should see a welcome message with your username.
3. **Install Burp Suite Community** from [PortSwigger](https://portswigger.net/burp/communitydownload) and open it once.
4. **Start your first lab.** Run `docker run -d --name juice-shop -p 127.0.0.1:3000:3000 bkimminich/juice-shop`, then open `http://localhost:3000` in your browser.
5. **Sign in to your AI tools.** All of them are free. Open a new terminal first.
   - **Antigravity (your main tool):** run `agy` and follow the sign-in prompt with your Google account. You can also install the [Antigravity app or its VS Code extension](https://antigravity.google/download).
   - **Codex (backup):** run `codex`, choose **Sign in with ChatGPT**, and use a free ChatGPT account.
   - **OpenCode (second backup):** run `opencode`, type `/connect`, choose **OpenCode Zen**, then pick a free model with `/models`.
   - **GitHub Copilot Free:** in VS Code, open the Copilot chat and sign in with your GitHub account.
6. **Save your proof.** Take a screenshot of the checklist and of Juice Shop open in your browser. Keep them for your week 1 notes.

Free AI plans may keep what you send them. Use these tools only on your labs and learning work, never on systems you do not own. Your labs only listen on your own laptop (127.0.0.1). Keep it that way.

## If something goes wrong

**"command not found" for agy, codex, opencode or semgrep**
Open a new terminal window, or run `source ~/.bashrc`.

**My AI tool says I reached my limit**
Free plans have limits that reset after a few hours or a day. Switch to one of your other tools and keep working. Your `AGENTS.md` file works in all of them.

**My AI tool refuses to help with a security task**
Tell it you are testing your own local practice lab (for example OWASP Juice Shop on `localhost:3000`) and what you are trying to learn. If it still refuses, switch tools or follow [How to Ask Questions](how-to-ask-questions.md).

**"Permission denied (publickey)" when testing GitHub**
Your key is not on GitHub yet, or you pasted only part of it. Run `cat ~/.ssh/id_ed25519.pub` and add the whole line again.

**"permission denied" when running docker**
Log out of Ubuntu and log back in once. The script added you to the docker group, and that needs a fresh login.

**A step failed with a red error**
Run `bash ~/security-setup.sh` again. It skips what is already installed. If it fails again, ask your AI tool about the exact error, then follow [How to Ask Questions](how-to-ask-questions.md).
