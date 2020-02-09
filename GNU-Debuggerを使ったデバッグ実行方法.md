## Nginxのdebug実行

Nginxはdebug中に504Gateway Timeoutが発生しないようにTimeout設定を変更する。下記のconfを `/etc/nginx/conf.d`の中にでも放り込んでおく。
```timeout.conf
proxy_connect_timeout       600;
proxy_send_timeout          600;
proxy_read_timeout          600;
send_timeout                600;
```

`ps aux | grep php-fpm | grep pool`

出てきたプロセスIDを控えておいて

`sudo gdb -p [process id]`

この状態で

`curl http://localhost/index.php` を実行すると、実行が完了せずにgdb側に捕捉される

あとは、gdb側でひたすらstep実行して読む。
