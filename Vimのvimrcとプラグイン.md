# vimのプラグインとdotfileをgitで管理する。

---
## gitで管理するためのファイルを作成する。
* dotfile用の管理ファイルを作成する。
  - `# mkdir ~/dotfiles`
  - このファイルに ".vimrc" を移動させる。
  - commit

---
## ﾌﾟﾗｷﾞﾝ管理用のファイルを作成する
* dotfiles内にvim用ファイルを作成
  - `# mkdir -p ~/dotfiles/_vim/bundle`
* プラギンををclone
  - `# cd ~/dotfiles/_vim/bundle`
  - ﾌﾟﾗｷﾞﾝ管理ﾌﾟﾗｷﾞﾝをclone
  - `# git clone https://github.com/Shougo/neobundle.vim`
  - 非同期でﾌﾟﾗｷﾞﾝをアップデートとかできるようにするﾌﾟﾗｷﾞﾝ
  - `# git clone https://github.com/Shougo/vimproc`

## ﾌﾟﾗｷﾞﾝ用にvimrcを編集
* `~/dotfiles/_vimrc`を編集
" プラギン設定
filetype off
if has('vim_starting')
    set runtimepath+=~/.vim/bundle/neobundle.vim
    call neobundle#begin(expand('~/.vim/bundle/'))
endif
" プラギン
NeoBundleFetch 'Shougo/neobundle.vim'
NeoBundle 'Shougo/vimproc'

call neobundle#end()

filetype plugin indent on
filetype indent on
syntax on

* でcommitしとく

## 後はln-sでdotfilesの中身をモノホンのところにｳｪｲｿｲﾔ

## vimを起動して:BundleInstallで自動インストール
* vimを起動し、コマンドを打つと、自動でインストールされる
  - :BundleInstall
* 更新する場合は
  - :BundleInstall!

## 参考サイト
* [脱初心者を目指すVimmerにオススメしたいVimプラグインや.vimrcの設定](http://qiita.com/jnchito/items/5141b3b01bced9f7f48f)
* [そろそろしっかりvimを使う。dotfilesのgithub管理とvundleの導入](http://holypp.hatenablog.com/entry/20110515/1305443997)
* [NeoBundleの導入](http://qiita.com/puriketu99/items/1c32d3f24cc2919203eb)



