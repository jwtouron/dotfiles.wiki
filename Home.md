# Installation

```bash
ssh-keygen -t ed25519 -C "your_email@example.com"
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519

git clone --bare git@github.com:jwtouron/dotfiles.git "$HOME/.local/share/dotfiles"
alias config='git --git-dir="$HOME/.local/share/dotfiles" --work-tree=$HOME'
config remote rm origin
config remote add origin git@github.com:jwtouron/dotfiles.git
config fetch -ap
config branch --set-upstream-to=origin/master master
config config --bool branch.master.sync true
config config status.showUntrackedFiles no
config checkout
```