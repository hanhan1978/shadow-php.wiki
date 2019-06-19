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
phpenv install 7.3.1
```
phpenvのデフォルトのconfigureオプションは `cat php-build/share/php-build/default_configure_options`

```
--without-pear
--with-gd
--enable-sockets
--with-jpeg-dir=/usr
--with-png-dir=/usr
--enable-exif
--enable-zip
--with-zlib
--with-zlib-dir=/usr
--with-bz2
--enable-intl
--with-kerberos
--with-openssl
--enable-soap
--enable-xmlreader
--with-xsl
--enable-ftp
--enable-cgi
--with-curl=/usr
--with-tidy
--with-xmlrpc
--enable-sysvsem
--enable-sysvshm
--enable-shmop
--with-mysqli=mysqlnd
--with-pdo-mysql=mysqlnd
--with-pdo-sqlite
--enable-pcntl
--with-readline
--enable-mbstring
--disable-debug
--enable-fpm
--enable-bcmath
--enable-phpdbg
```

なので、一般的に必要とされるものはだいたい入ってる。phpdbgもデフォで入る。

デバッグ情報付きでコンパイルする場合
```
PHP_BUILD_CONFIGURE_OPTS="--enable-debug" phpenv install 7.3.5
```
これで動くのかは検証中


または、上記のphp-buildのdefault-optionを直接書き換える
`--disable-debug` -> `--enable-debug`
こっちのが確実

# php-fpmのデバッグ実行
https://gist.github.com/guilhermeblanco/894d3288e17d4cd11f19f58d9c0fd253