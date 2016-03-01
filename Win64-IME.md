IMEの制御とC/Migemoを組み込みました

IMEの制御はパッチを見直し、デッドロックを解消しています。再変換と前後を考慮した変換候補の選択の機能も利用できます。  
C/MigemoはEmacs25のダイナミックライブラリ機能とisearchのプラグイン機能を利用して再実装しました。  

## Install

* win64-imeブランチをコンパイルしてください
* Emacs本体はconfigureパラメーターに--with-modulesが必要です
* modules/mod-cmigemoにてmakeし、cmigemo.el.gz, cmigemo.elc, mod-cmigemo.dllをload-pathの通ったディレクトリにおいてください。  
utf8.dにできる辞書はetc/utf8.dとしてコピーしてください。($prefix/share/emacs/25.?.?/etc/utf8.d)

(require 'cmigemo)でロードします。

## 利用方法

Emacs25のisearch-modeではプラグインをM-sプリフィックスで切り替えます
* M-s w wordモード
* M-s _ symbolモード
* M-s ' character-foldモード
* M-s r regexpモード

cmigemoをロードするとこれに加え  
* M-s m migemoモード  
が有効になります。  
isearchが開始した時にバッファのコーディングシステムを判定し、日本語の場合はデフォルトがmigemoモードになります。

## Bugs  
cmigemo-dabbrevはテストしていません