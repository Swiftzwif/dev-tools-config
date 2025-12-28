# Development Tools Configuration

Jay's development tool configurations for Git, VSCode/Cursor, and other tools.

## Contents

- **Git**: Global configuration template with useful aliases
- **VSCode**: Editor settings and keybindings (if applicable)

## Quick Install

### Git Configuration

```bash
git clone https://github.com/Swiftzwif/dev-tools-config.git ~/.dotfiles/dev-tools
cp ~/.dotfiles/dev-tools/git/gitconfig.template ~/.gitconfig

# Edit with your information
nano ~/.gitconfig
# Update user.email and user.name
```

### VSCode/Cursor

```bash
cp ~/.dotfiles/dev-tools/vscode/settings.json ~/.config/Code/User/
cp ~/.dotfiles/dev-tools/vscode/keybindings.json ~/.config/Code/User/
```

## Git Configuration Features

### Useful Aliases

```bash
git st        # Short for git status
git co        # Short for git checkout
git br        # Short for git branch
git cm        # Short for git commit -m
git lg        # Beautiful log graph
git last      # Show last commit
git unstage   # Unstage files
git amend     # Amend last commit without editing message
```

### Smart Defaults

- **Default branch**: `main` instead of `master`
- **Auto setup remote**: Automatically set upstream on push
- **Prune on fetch**: Remove deleted remote branches
- **Color diff**: Enhanced diff visualization
- **GitHub credential helper**: Integrated with `gh` CLI

## Customization

### Add More Git Aliases

Edit `~/.gitconfig`:

```ini
[alias]
	your-alias = your-command
```

### Configure Git Editor

```ini
[core]
	editor = code --wait    # For VSCode
	editor = nvim           # For Neovim (default)
	editor = vim            # For Vim
```

### Git Signing Commits

Add GPG signing:

```ini
[user]
	signingkey = YOUR_GPG_KEY_ID

[commit]
	gpgsign = true
```

## VSCode Settings (if included)

The VSCode settings typically include:

- Editor preferences
- Theme and color customization
- Extension settings
- Keybinding configurations

## Git Credential Helpers

This configuration uses GitHub CLI (`gh`) for credential management:

```bash
# Install GitHub CLI
sudo apt install gh

# Authenticate
gh auth login

# Credentials will be automatically managed for GitHub operations
```

## Prerequisites

### Git

```bash
# Ubuntu/Debian
sudo apt install git

# Verify installation
git --version
```

### GitHub CLI (Recommended)

```bash
# Ubuntu/Debian
sudo apt install gh

# Or via official script
curl -fsSL https://cli.github.com/packages/githubcli-archive-keyring.gpg | sudo dd of=/usr/share/keyrings/githubcli-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" | sudo tee /etc/apt/sources.list.d/github-cli.list > /dev/null
sudo apt update
sudo apt install gh
```

### VSCode/Cursor

```bash
# VSCode
sudo apt install code

# Or download from: https://code.visualstudio.com/

# Cursor (alternative)
# Download from: https://cursor.sh/
```

## Global Git Ignore

Create `~/.config/git/ignore` for global ignore rules:

```bash
mkdir -p ~/.config/git
cat > ~/.config/git/ignore << 'EOF'
# OS Files
.DS_Store
Thumbs.db

# Editor Files
.vscode/
.idea/
*.swp
*.swo
*~

# Build Artifacts
node_modules/
dist/
build/
*.pyc
__pycache__/

# Environment Files
.env
.env.local
EOF
```

## Migration Workflow

When setting up a new machine:

1. Clone this repository
2. Copy git config template
3. Update with your name and email
4. Authenticate GitHub CLI
5. Copy VSCode settings (if applicable)
6. Test with a git operation

## Troubleshooting

### Git credential errors

```bash
# Reauth with GitHub CLI
gh auth login

# Verify authentication
gh auth status
```

### VSCode settings not applying

```bash
# Verify settings location
ls -la ~/.config/Code/User/

# Restart VSCode
code --disable-extensions  # Test without extensions
```

## License

Personal development tool configurations - free to use and modify.

## See Also

- [shell-dotfiles](https://github.com/Swiftzwif/shell-dotfiles) - Shell configuration
- [nvim-config](https://github.com/Swiftzwif/nvim-config) - Neovim setup
- [i3wm-desktop](https://github.com/Swiftzwif/i3wm-desktop) - Desktop environment
