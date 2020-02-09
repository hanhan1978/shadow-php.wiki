gdbは、慣れるまで使いこなすのが大変です。まずは`php-cli`を使った簡単な使い方を例の通りにやってみましょう。

# `php-cli`の実行をデバッグ

実行するPHPのファイルの中身
```test.php
<?php
echo strcmp('aiueo', '12345');
```

次に`php-cli`を`gdb`経由で立ち上げます。root権限が必要なのでsudoを使います。phpを絶対pathで指定しましょう。
```bash
$ sudo gdb ~/.phpenv/versions/7.4.2_debug/bin/php
```

このように、`(gdb)`のプロンプトが表示されれば、成功です。
```bash
$ sudo gdb ~/.phpenv/versions/7.4.2_debug/bin/php
GNU gdb (Ubuntu 8.1-0ubuntu3.2) 8.1.0.20180409-git
Copyright (C) 2018 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later <http://gnu.org/licenses/gpl.html>
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.  Type "show copying"
and "show warranty" for details.
This GDB was configured as "x86_64-linux-gnu".
Type "show configuration" for configuration details.
For bug reporting instructions, please see:
<http://www.gnu.org/software/gdb/bugs/>.
Find the GDB manual and other documentation resources online at:
<http://www.gnu.org/software/gdb/documentation/>.
For help, type "help".
Type "apropos word" to search for commands related to "word"...
Reading symbols from /home/hanhan/.phpenv/versions/7.4.2_debug/bin/php...done.
(gdb)
```

## gdbの初歩的な使い方。

テスト記述した`strcmp`関数の実行途中で実行を止めてみましょう。PHP標準関数のC言語としての関数名は`zif_[関数名]`になります。
```bash
(gdb) b zif_strcmp
Breakpoint 1 at 0x891ab1: file /home/hanhan/php-srcs/source/7.4.2_debug/Zend/zend_builtin_functions.c, line 600.
```

実行を行うと、`strcmp`の実行箇所で止まります。
```bash
(gdb) run test.php
Starting program: /home/hanhan/.phpenv/versions/7.4.2_debug/bin/php test.php
[Thread debugging using libthread_db enabled]
Using host libthread_db library "/lib/x86_64-linux-gnu/libthread_db.so.1".

Breakpoint 1, zif_strcmp (execute_data=0x7fffec614080, return_value=0x7fffec614070)
    at /home/hanhan/php-srcs/source/7.4.2_debug/Zend/zend_builtin_functions.c:600
600     {
```

これだけだと、何がなんだか分かりずらいので、`list`コマンドを打ちます。停止した箇所周辺のソースコードが見れます。
```bash
(gdb) list
595     /* }}} */
596
597     /* {{{ proto int strcmp(string str1, string str2)
598        Binary safe string comparison */
599     ZEND_FUNCTION(strcmp)
600     {
601             zend_string *s1, *s2;
602
603             ZEND_PARSE_PARAMETERS_START(2, 2)
604                     Z_PARAM_STR(s1)
```

私が一番よく使うのは、`backtrace`コマンドです。省略形で`bt`でも大丈夫です。これによって、PHPのソースコードがどんな順番でコールされていっているのかが、丸わかりです。
```bash
(gdb) bt
#0  zval_get_type (pz=0x7fffec6140d0) at /home/hanhan/php-srcs/source/7.4.2_debug/Zend/zend_types.h:441
#1  0x0000555555de4a6c in zend_parse_arg_str (arg=0x7fffec6140d0, dest=0x7fffffffa7a8, check_null=0)
    at /home/hanhan/php-srcs/source/7.4.2_debug/Zend/zend_API.h:1611
#2  0x0000555555de5c24 in zif_strcmp (execute_data=0x7fffec614080, return_value=0x7fffec614070)
    at /home/hanhan/php-srcs/source/7.4.2_debug/Zend/zend_builtin_functions.c:604
#3  0x0000555555e3a9b0 in execute_internal (execute_data=0x7fffec614080, return_value=0x7fffec614070)
    at /home/hanhan/php-srcs/source/7.4.2_debug/Zend/zend_execute.c:3381
#4  0x00007fffeb5f3679 in xdebug_execute_internal (current_execute_data=0x7fffec614080, return_value=0x7fffec614070)
    at /home/hanhan/php-srcs/source/xdebug-2.9.1/src/base/base.c:466
#5  0x0000555555e41b83 in ZEND_DO_FCALL_SPEC_RETVAL_USED_HANDLER ()
    at /home/hanhan/php-srcs/source/7.4.2_debug/Zend/zend_vm_execute.h:1732
#6  0x0000555555e45159 in ZEND_USER_OPCODE_SPEC_HANDLER ()
    at /home/hanhan/php-srcs/source/7.4.2_debug/Zend/zend_vm_execute.h:2647
#7  0x0000555555eab2a3 in execute_ex (ex=0x7fffec614020)
    at /home/hanhan/php-srcs/source/7.4.2_debug/Zend/zend_vm_execute.h:53893
#8  0x00007fffeb5f31c7 in xdebug_execute_ex (execute_data=0x7fffec614020)
    at /home/hanhan/php-srcs/source/xdebug-2.9.1/src/base/base.c:380
#9  0x0000555555eaf317 in zend_execute (op_array=0x7fffec681300, return_value=0x0)
    at /home/hanhan/php-srcs/source/7.4.2_debug/Zend/zend_vm_execute.h:57913
#10 0x0000555555dc5da5 in zend_execute_scripts (type=8, retval=0x0, file_count=3)
    at /home/hanhan/php-srcs/source/7.4.2_debug/Zend/zend.c:1665
#11 0x0000555555d08382 in php_execute_script (primary_file=0x7fffffffd100)
    at /home/hanhan/php-srcs/source/7.4.2_debug/main/main.c:2617
#12 0x0000555555eb2082 in do_cli (argc=2, argv=0x555556b7f7e0)
    at /home/hanhan/php-srcs/source/7.4.2_debug/sapi/cli/php_cli.c:961
#13 0x0000555555eb337c in main (argc=2, argv=0x555556b7f7e0)
    at /home/hanhan/php-srcs/source/7.4.2_debug/sapi/cli/php_cli.c:1352
```

## 最低限覚えておくコマンド
- break <where>
ブレークポイントを設定します。
- list
現在停止している箇所周辺のソースコードを表示します。
- backtrace
バックトレースを表示します。
- step
次の実行行に移動します。関数呼び出しがあれば、その関数内に入っていきます。
- next
次の実行行に移動しますが、関数呼び出しがあっても、その関数内には入っていきません。
- continue
次のブレークポイントに移動します。

## PHP標準の`.gdbinit`を利用する。
`.gdbinit`は`gdb`を利用する時の便利な処理を定式化したものです。PHPのソースコードにも存在するので、使ってみましょう。`x`オプションで指定します。場所はPHPソースコードのルートディレクトリにあります。

```bash
$ sudo gdb -x ~/php-srcs/source/7.4.2_debug/.gdbinit ~/.phpenv/versions/7.4.2_debug/bin/php
```

`gdbinit`ファイルの中身を見ると、PHPのソースコードを読みやすくするための定形コマンドが用意されています。例えば、`strcmp`で停止した箇所で、`print_zstr`, `zbacktrace`を使ってみます。

```bash
(gdb) list
601             zend_string *s1, *s2;
602
603             ZEND_PARSE_PARAMETERS_START(2, 2)
604                     Z_PARAM_STR(s1)
605                     Z_PARAM_STR(s2)
606             ZEND_PARSE_PARAMETERS_END();
607
608             RETURN_LONG(zend_binary_strcmp(ZSTR_VAL(s1), ZSTR_LEN(s1), ZSTR_VAL(s2), ZSTR_LEN(s2)));
609     }
610     /* }}} */
(gdb) print_zstr s2
string(5) "12345"
(gdb) print_zstr s1
string(5) "aiueo"
(gdb) zbacktrace
[0x7fffec614080] strcmp("aiueo", "12345") [internal function]
[0x7fffec614020] (main) /home/hanhan/dev/hanhan/work/phperkaigi2020/test.php:4
```

このように、文字列の中身をみたり、zend_engine上でのバックトレースが見れたりします。



# `php-fpm`で実行されるファイルのdebug実行
PHPといえば、ウェブアプリケーションとして利用されることがほとんどでしょう。`php-fpm`で実行される処理をステップ実行することで、PHPがウェブアプリケーションとして動作する時の処理を詳細に追いかけることができます。

## Nginxの設定
最低限、以下のような設定をおこなってください。fastcgiでproxyした時にタイムアウトしてしまわないように値を600sに延ばしておきます。
```
    root /home/hanhan/dev/hanhan/phpstudy/htdocs;
    # pass PHP scripts to FastCGI server
    #
    location ~ \.php$ {
       include snippets/fastcgi-php.conf;
       fastcgi_send_timeout 600s;
       fastcgi_read_timeout 600s;
       fastcgi_pass 127.0.0.1:9000;
    }
```

Nginxもdebug中に504Gateway Timeoutが発生しないようにTimeout設定を変更します。下記のconfを `/etc/nginx/conf.d`の中にでも放り込んでおく。
```timeout.conf
proxy_connect_timeout       600;
proxy_send_timeout          600;
proxy_read_timeout          600;
send_timeout                600;
```

## php-fpmの設定
まずはプロセスIDを使って`gdb`でデバッグを行いたいので、`php-fpm`が立ち上げるpoolプロセスを1つに限定してしまいます。
設定ファイルは`$HOME/.phpenv/versions/[phpのバージョン]/etc/php-fpm.d/www.conf`です。
```conf
pm = static
pm.max_children = 1
pm.start_servers = 1
pm.max_spare_servers = 1
```

ここまで設定すれば準備完了です。nginxとphp-fpmを起動してみましょう。

```bash
$ sudo nginx
$ php-fpm
$ ps aux | grep php-fpm
hanhan   11361  0.0  0.0 366968 13120 ?        Ss   05:46   0:00 php-fpm: master process (/home/hanhan/.phpenv/versions/7.4.2_debug/etc/php-fpm.conf)
hanhan   11362  0.0  0.0 366968  8308 ?        S    05:46   0:00 php-fpm: pool www
```
このように、poolのプロセスが一つだけになっていれば成功です。上の例だと`11362`がpoolのプロセスIDです。

## gdbでphp-fpmのプロセスをデバッグする

サンプルで利用するPHPのファイル
```PHP
<?php

echo "This is index.<BR>";

$str1 = 'abcde';
$str2 = '12345';

$result = strcmp($str1, $str2);

echo "st1 = {$str1}, str2 = {$str2}, strcmp result => {$result}<br>";
```

ブラウザから見ると、このように見えます。
![sample index page](https://github.com/hanhan1978/shadow-php/blob/master/images/sample_index.png)

プロセスをgdbでデバッグします。
```bash
$ sudo gdb -p [process id]
.....(省略)....
(gdb)
```
この状態で、他のコマンドラインから`curl http://localhost/index.php` を実行すると、curlの実行が完了せず`待ち`の状態になります。

あとは、gdb側でひたすらstep実行して読みます。この先は、`php-cli`の時と手順は同じです。このようにプロセスIDを指定して`gdb`を行うことで任意のスクリプトをデバッグすることが可能になります。
