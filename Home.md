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
https://github.com/phpenv/phpenv のREADMEに従って、php-buildを併用してインストール。

```
PHP_BUILD_CONFIGURE_OPTS="--enable-phpdbg" phpenv install 7.3.1
```
インストール実行時に、追加のconfigureオプションを指定して、phpdbgを有効にしておく。