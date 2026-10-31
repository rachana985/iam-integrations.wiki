# Complete Step-by-Step: Enable SSH Signing Key on GitHub (macOS)

Full walkthrough specifically for **macOS** with verifications at each step. 🍎

---

## 📋 Prerequisites

Before starting, you need **Git** and **SSH** (OpenSSH) installed on your Mac.

### 1️⃣ Git (version 2.34+)

#### Check if installed:
```bash
git --version
```

**Expected:** `git version 2.34.0` or higher

#### If missing or outdated — Install/Update:

**Option A: Via Homebrew (recommended)**
```bash
# Install Homebrew first if you don't have it
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install Git
brew install git

# Or upgrade existing
brew upgrade git
```

**Option B: Via Xcode Command Line Tools**
```bash
xcode-select --install
```

**Option C: Download installer**
From https://git-scm.com/download/mac

#### ✅ Verify after install:
```bash
git --version
which git
```
**Expected:**
```
git version 2.43.0
/opt/homebrew/bin/git    # (Apple Silicon)
# or /usr/local/bin/git  # (Intel Mac)
```

---

### 2️⃣ OpenSSH (version 8.0+)

#### Check if installed:
```bash
ssh -V
```

**Expected:** `OpenSSH_8.x` or higher

macOS ships with OpenSSH pre-installed. Modern macOS versions (Monterey, Ventura, Sonoma) include OpenSSH 8.6+.

#### If outdated (rare) — Update via Homebrew:
```bash
brew install openssh
```

#### ✅ Verify:
```bash
ssh -V
ssh-keygen --help 2>&1 | head -1
which ssh-keygen
```

**Expected:**
```
OpenSSH_9.0p1, LibreSSL 3.3.6
usage: ssh-keygen [-q] [-a rounds] ...
/usr/bin/ssh-keygen
```

---

### ✅ Prerequisites Checklist

Before proceeding, confirm:

- [ ] `git --version` shows **2.34+**
- [ ] `ssh -V` shows **OpenSSH 8.0+**
- [ ] `which git` returns a valid path
- [ ] `which ssh-keygen` returns a valid path
- [ ] You have a **GitHub account**
- [ ] You can access **Terminal.app** or **iTerm2**

Once all are checked ✅, proceed to Step 1.

---

## 🔑 Step 1: Generate SSH Signing Key

```bash
ssh-keygen -t ed25519 -C "your_email@example.com" -f ~/.ssh/id_ed25519_signing
```

### Prompts:
- **Passphrase:** Press **Enter** twice (empty) — no passphrase

### ✅ Verification:
```bash
ls -l ~/.ssh/id_ed25519_signing*
```

**Expected output:**
```
-rw-------  1 you  staff  411 Jan 15 10:00 /Users/you/.ssh/id_ed25519_signing
-rw-r--r--  1 you  staff   99 Jan 15 10:00 /Users/you/.ssh/id_ed25519_signing.pub
```

---

## 📋 Step 2: Copy the Public Key

```bash
pbcopy < ~/.ssh/id_ed25519_signing.pub
```

### ✅ Verification:
Display it to confirm:
```bash
cat ~/.ssh/id_ed25519_signing.pub
```

**Expected format:**
```
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIH1a2bC3dE4fG5hI6jK7lM8nO9pQ0rStUvWxYz your_email@example.com
```

The key is now in your clipboard ✅

---

## 🌐 Step 3: Add Public Key to GitHub as SIGNING Key

1. Go to **GitHub.com** → Click **profile picture** (top-right) → **Settings**
2. Left sidebar → **SSH and GPG keys**
3. Click **New SSH key**
4. Fill in:
   - **Title:** `Signing Key - MacBook` (or your device name)
   - **Key type:** ⚠️ Select **"Signing Key"** from dropdown (NOT Authentication!)
   - **Key:** Paste (`Cmd+V`) the key from clipboard
5. Click **Add SSH key**
6. Confirm with GitHub password/2FA if prompted

**Direct link:** https://github.com/settings/keys

### ✅ Verification:
Your key should appear under the **"Signing keys"** section (not "Authentication keys").

---

## 🔧 Step 4: Configure `~/.ssh/config` File

The SSH config file lets you manage multiple SSH keys and set defaults. This is especially useful if you have **separate keys for authentication and signing**, or **multiple GitHub accounts**.

### Create / Edit `~/.ssh/config`

```bash
# Create the file if it doesn't exist
touch ~/.ssh/config

# Set correct permissions (critical!)
chmod 600 ~/.ssh/config

# Open in your preferred editor
nano ~/.ssh/config
# or
code ~/.ssh/config
# or
vim ~/.ssh/config
```

### Add the following configuration:

```ssh-config
# ===== GitHub =====
Host github.com
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_ed25519_signing
  IdentitiesOnly yes
  AddKeysToAgent yes
  UseKeychain yes

# ===== Global defaults =====
Host *
  AddKeysToAgent yes
  UseKeychain yes
  ServerAliveInterval 60
```

### Configuration Explained:

| Option | Purpose |
|--------|---------|
| `Host github.com` | Alias for `git@github.com` connections |
| `HostName` | The actual server to connect to |
| `User git` | Default user for GitHub SSH |
| `IdentityFile` | Private key to use for this host |
| `IdentitiesOnly yes` | Only use the specified key (prevents trying all keys) |
| `AddKeysToAgent yes` | Automatically load key into ssh-agent |
| `UseKeychain yes` | 🍎 **macOS only** — stores passphrase in Keychain |
| `ServerAliveInterval` | Keeps connection alive (prevents timeouts) |

### 🔒 Set Correct Permissions:

```bash
chmod 600 ~/.ssh/config
chmod 600 ~/.ssh/id_ed25519_signing
chmod 644 ~/.ssh/id_ed25519_signing.pub
chmod 700 ~/.ssh
```

### ✅ Verification:

```bash
# Check file exists with correct permissions
ls -l ~/.ssh/config
# Expected: -rw-------  1 you  staff  ... /Users/you/.ssh/config

# Display contents
cat ~/.ssh/config

# Test SSH connection to GitHub
ssh -T git@github.com
```

**Expected test output:**
```
Hi YourUsername! You've successfully authenticated, but GitHub does not provide shell access.
```

> 💡 If you get "Permission denied," you may need to also add this key as an **Authentication Key** on GitHub, or use a separate auth key.

---

### 🔀 Advanced: Separate Auth and Signing Keys

If you want **different keys** for authentication vs. signing (recommended for security):

```bash
# Generate a separate authentication key
ssh-keygen -t ed25519 -C "your_email@example.com" -f ~/.ssh/id_ed25519_auth
```

Add it to GitHub as **Authentication Key**, then update `~/.ssh/config`:

```ssh-config
# ===== GitHub (Authentication) =====
Host github.com
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_ed25519_auth
  IdentitiesOnly yes
  AddKeysToAgent yes
  UseKeychain yes

# ===== Global defaults =====
Host *
  AddKeysToAgent yes
  UseKeychain yes
  ServerAliveInterval 60
```

The signing key is referenced by **Git config** (next step), not SSH config — so they're separate.

---

### 🏢 Advanced: Multiple GitHub Accounts

If you have **personal** and **work** GitHub accounts:

```ssh-config
# ===== Personal GitHub =====
Host github.com-personal
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_ed25519_personal
  IdentitiesOnly yes
  AddKeysToAgent yes
  UseKeychain yes

# ===== Work GitHub =====
Host github.com-work
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_ed25519_work
  IdentitiesOnly yes
  AddKeysToAgent yes
  UseKeychain yes
```

Then clone repos using the alias:
```bash
# Personal repo
git clone git@github.com-personal:username/repo.git

# Work repo
git clone git@github.com-work:org/repo.git
```

---

## ⚙️ Step 5: Configure Git for SSH Signing

```bash
# Use SSH (not GPG) for signing
git config --global gpg.format ssh

# Point to your public signing key
git config --global user.signingkey ~/.ssh/id_ed25519_signing.pub

# Auto-sign all commits
git config --global commit.gpgsign true

# Auto-sign all tags (optional)
git config --global tag.gpgsign true
```

### ✅ Verification:
```bash
git config --global --list | grep -E "sign|gpg"
```

**Expected output:**
```
gpg.format=ssh
user.signingkey=/Users/you/.ssh/id_ed25519_signing.pub
commit.gpgsign=true
tag.gpgsign=true
```

---

## 👤 Step 6: Verify Git User Config

```bash
git config --global user.name
git config --global user.email
```

### ✅ Verification:
`user.email` **must match** your GitHub email.

If not set correctly:
```bash
git config --global user.name "Your Name"
git config --global user.email "your_email@example.com"
```

---

## 📝 Step 7: Set Up Allowed Signers File

This enables local signature verification.

```bash
# Create directory and file
mkdir -p ~/.config/git
touch ~/.config/git/allowed_signers

# Add your signing key with your email
echo "$(git config --global user.email) $(cat ~/.ssh/id_ed25519_signing.pub)" >> ~/.config/git/allowed_signers

# Configure Git to use it
git config --global gpg.ssh.allowedSignersFile ~/.config/git/allowed_signers
```

### ✅ Verification:
```bash
cat ~/.config/git/allowed_signers
```

**Expected output:**
```
your_email@example.com ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIH... your_email@example.com
```

---

## 🧪 Step 8: Test with a Local Signed Commit

### Create a test repo:
```bash
mkdir ~/signing-test && cd ~/signing-test
git init
echo "test" > test.txt
git add test.txt
git commit -m "Test signed commit"
```

### ✅ Verification 1: Full signature output
```bash
git log --show-signature -1
```

**Expected output:**
```
commit abc1234...
Good "git" signature for your_email@example.com with ED25519 key SHA256:xyz...
Author: Your Name <your_email@example.com>
Date:   Mon Jan 15 10:00:00 2024 -0500

    Test signed commit
```

✅ **"Good signature" = success!**

### ✅ Verification 2: Quick status check
```bash
git log -1 --pretty="format:%G? %GS"
```

**Expected output:**
```
G Your Name
```
`G` = **Good signature** ✅

### Clean up:
```bash
cd ~
rm -rf ~/signing-test
```

---

## 🌐 Step 9: Test with Real GitHub Repo

### Push a signed commit:
```bash
cd /path/to/your/github/repo

# Make an empty signed commit for testing
git commit --allow-empty -m "Testing SSH signing on GitHub"
git push
```

### ✅ Verification: GitHub UI
1. Go to your repo on **github.com**
2. Click **Commits**
3. Find your latest commit
4. Look for green **"Verified"** badge

**Expected on GitHub:**
```
┌─────────────────────────────────────────────────┐
│ Testing SSH signing on GitHub                    │
│ YourName committed just now        [✓ Verified]  │
└─────────────────────────────────────────────────┘
```

Click **"Verified"** to see:
```
┌────────────────────────────────────────────┐
│ ✅ Verified                                 │
│ This commit was signed with the committer's │
│ verified signature.                         │
│ SSH key fingerprint: SHA256:xyz...          │
└────────────────────────────────────────────┘
```

---

## 🎉 Step 10: Final Comprehensive Verification

Run this complete check:

```bash
echo "=== macOS Signing Setup Verification ==="

echo -e "\n1. Git Version:"
git --version

echo -e "\n2. OpenSSH Version:"
ssh -V

echo -e "\n3. SSH Config:"
cat ~/.ssh/config 2>/dev/null || echo "⚠️  No SSH config!"

echo -e "\n4. Signing Config:"
git config --global --list | grep -E "sign|gpg|user"

echo -e "\n5. SSH Key Files:"
ls -l ~/.ssh/id_ed25519_signing*

echo -e "\n6. Allowed Signers:"
cat ~/.config/git/allowed_signers 2>/dev/null || echo "⚠️  File not found!"

echo -e "\n7. GitHub SSH Connection Test:"
ssh -T git