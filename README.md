# git-101-demo
Demo repo for a Git learning workshop I'm running

git config --global user.name "Your Name"
git config --global user.email yourname@example.com
git config --global pull.rebase false
echo .DS_Store >> ~/.gitignore_global
git config --global core.excludesfile ~/.gitignore_global
git config --global core.editor "cursor --wait"

ls ~/.ssh/id_ed25519.pub

ssh-keygen -t ed25519

cat ~/.ssh/id_ed25519.pub

ssh -T git@github.com