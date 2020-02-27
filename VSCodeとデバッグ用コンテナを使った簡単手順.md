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

