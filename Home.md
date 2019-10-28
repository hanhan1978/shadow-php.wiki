# 目的
php-fpmでHello Worldがどのように実行されるのかを、できるだけ詳細に追いかける。
php-fpmの php_sapi_nameは `fpm-fcgi`


# Refererences
## 単語
- SAPI（エスエイピーアイ） PHPスクリプトはSAPIを通じて実行される。（この表現は曖昧なので訂正が必要）

## Slides & Blogs
- [php-src の歩き方](https://www.slideshare.net/do_aki/phpsrc)
- [PHP による hello world 入門](http://tech.respect-pal.jp/php-helloworld/)
- [PHPでのデバッグ方法](https://techblog.yahoo.co.jp/tips/php/)
- [PHP AST徹底解説](https://www.slideshare.net/do_aki/php-ast)
- [PHPとSAPIとZend Engine3と](https://www.slideshare.net/do_aki/php-sapi-zendengine3)

## GNU GLOBALS
- [PHP7.3](https://src.hanhans.net/php73/)
- [PHP7.2](https://src.hanhans.net/php72/)
- [PHP5.5](https://src.hanhans.net/php55/)

## memo
とりあえず、全体的にダラッと書いていく。
長くなってきたら、ページ分割。

## PHPのソースインストール
[phpenv+php-buildでのDebug用PHPのビルド](https://blog.hanhans.net/2019/10/14/phpenv-use-alt-name/)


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

## ソースリーディングに役立つ基本知識

- [PHPソースコードのマクロ解説](PHPソースコードのマクロ解説)