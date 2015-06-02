# dotfileをgitで管理する。

---
## dotfileを管理するためのディレクトリを作成する。
```
mkdir ~/dotfiles
mv  ~/.vimrc ~/dotfiles/_vimrc
mv  ~/.gvimrc ~/dotfiles/_gvimrc
ln -s ~/dotfiles/_vimrc ~/.vimrc
ln -s ~/dotfiles/_gvimrc ~/.gvimrc
```

---
## ローカルリポジトリの作成
```
# cd ~/dotfiles
# git init
# touch README.md
git commit -m "first commit"
git remote add origin git@github.com:hnron/dotfiles
git push origin master
```

---
