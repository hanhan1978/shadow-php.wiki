# 準備するもの
### 1. VSCode
インストールする拡張
  - Remote containers
  - C/C++

### 2. Docker
Docker for MacでもWindowsでもOSに合わせてインストールしておく。

# コンテナをpull
```
docker pull hanhan1978/php-debug:latest
```

試しにgdbを使ってみる
```
$ docker run --rm -it --cap-add=SYS_PTRACE --security-opt seccomp=unconfined hanhan1978/php-debug bash
$ gdb --args php -a
(gdb) b php_var_dump
Breakpoint 1 at 0x5a8f68: file /usr/local/php-src/ext/standard/var.c, line 96.
(gdb) run
Starting program: /usr/local/bin/php -a
Interactive shell

php > var_dump("foo");

Breakpoint 1, php_var_dump (struc=0x7ffff3e130d0, level=1) at /usr/local/php-src/ext/standard/var.c:96
96		int is_ref = 0;
(gdb) 
```
※quitで終了できます。

s -> ステップイン
n -> ステップオーバー
c -> 次のbreakpointまで実行


# VSCodeを起動
Remote Containerをクリック

<img src="https://github.com/hanhan1978/shadow-php/blob/master/images/vscode_01.png" width="300">

pull済みのローカルコンテナを新しいウィンドウで開く

<img src="https://github.com/hanhan1978/shadow-php/blob/master/images/vscode_02.png" width="300">

Debug実行のタブを開いて、JSONファイルの追加をクリック

<img src="https://github.com/hanhan1978/shadow-php/blob/master/images/vscode_03.png" width="300">

最初はコンテナ内に、デバッグ用拡張が入ってないので、追加をクリック

<img src="https://github.com/hanhan1978/shadow-php/blob/master/images/vscode_04.png" width="400">

C/C++拡張をインストールしてリロード

<img src="https://github.com/hanhan1978/shadow-php/blob/master/images/vscode_05.png" width="400">

再度、JSONファイルの追加を行うと、C++が選べるようになっているので選択して追加

<img src="https://github.com/hanhan1978/shadow-php/blob/master/images/vscode_06.png" width="400">

JSONファイルは、赤字の部分を編集。PHPをインタラクティブモードで開くように設定

<img src="https://github.com/hanhan1978/shadow-php/blob/master/images/vscode_07.png" width="700">

ブレークポイントは、コマンドではなく、GUIの左ペインから追加する。

<img src="https://github.com/hanhan1978/shadow-php/blob/master/images/vscode_08.png" width="300">

PHPのインタラクティブシェルは、Terminalタブに出てくるのでTerminalタブを開いておく。
デバッグの緑矢印をクリックしたあと、適当に `var_dump`を実行して見る。

<img src="https://github.com/hanhan1978/shadow-php/blob/master/images/vscode_09.png" width="300">

ブレークポイントが適切に設定されていれば、GUI上で該当ソースコードが表示される。
以後のステップ実行は、F10, F11, F12のショートカットを使うか、GUIのステップ実行用のメニュー（下図の右上に表示されている）から行う。

<img src="https://github.com/hanhan1978/shadow-php/blob/master/images/vscode_10.png" width="700">