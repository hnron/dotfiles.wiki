# vimのプラグインとdotfileをgitで管理する。

## gitでプラグインを管理するためのファイルを作成する。
* ditfiles内にvim用ファイルを作成
  - `# mkdir -p ~/dotfiles/_vim/bundle`
* プラグインをclone
  - `# cd ~/dotfiles/_vim/bundle`
  - プラグインを管理できるNeoBundleをclone
  - `# git clone https://github.com/Shougo/neobundle.vim`
  - 非同期でプラグイン等をアップデートとかできるようにするやつ
  - `# git clone https://github.com/Shougo/vimproc`

## プラグインを追加するためにvimrcを編集
* `~/dotfiles/_vimrc`を編集
```
" Plugin Setting
filetype off
if has('vim_starting')
    set runtimepath+=~/.vim/bundle/neobundle.vim
    call neobundle#begin(expand('~/.vim/bundle/'))
endif
" Plugins
NeoBundleFetch 'Shougo/neobundle.vim'
NeoBundle 'Shougo/vimproc'

call neobundle#end()

filetype plugin indent on
filetype indent on
syntax on
```

* 変更をcommitしておく
```
# git add .
# git commit -m "NeoBundleを追加"
# git push origin master
```

## vimファイルを~/.vimにシンボリックリンクする
`# ln -s ~/dotfile/_vim ~/.vim

## vimを起動して:BundleInstallで自動インストール
* vimを起動し、コマンドを打つと、自動でインストールされる
  - :BundleInstall
* 更新する場合は
  - :BundleInstall!

## gitignoreの管理
`# vim ~/dotfiles/.gitignore`
１行追加
`/vimfiles/bundle/`
後はリモートホストに保存する
```
git add .
git commit -m "add gitignore"
git push origin master
```

## 新しいプラグインを追加する場合
* `NeoBundle`がずらずらと書かれている下の行に
```
...
NeoBundleFetch 'Shougo/neobundle.vim'
NeoBundle 'Shougo/vimproc'
" インデントに色を付けて見やすくする
NeoBundle 'nathanaelkane/vim-indent-guides'
" vimを立ち上げたときに、自動的にvim-indent-guidesをオンにする
let g:indent_guides_enable_on_vim_startup = 1
...
```
* こんな感じで追記

## 導入したプラグイン一覧
* プラグイン管理プラグイン
  - NeoBundleFetch 'Shougo/neobundle.vim'
* 非同期処理のやつ
  - NeoBundle 'Shougo/vimproc'
* インデントに色をつける
  - NeoBundle 'nathanaelkane/vim-indent-guides'

## 参考サイト
* [脱初心者を目指すVimmerにオススメしたいVimプラグインや.vimrcの設定](http://qiita.com/jnchito/items/5141b3b01bced9f7f48f)
* [そろそろしっかりvimを使う。dotfilesのgithub管理とvundleの導入](http://holypp.hatenablog.com/entry/20110515/1305443997)
* [NeoBundleの導入](http://qiita.com/puriketu99/items/1c32d3f24cc2919203eb)



