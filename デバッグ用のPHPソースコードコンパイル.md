PHPのソースコードを普通にコンパイルしただけでは、ステップ実行を行うことは出来ません。`--enable-debug` オプションを付与してコンパイルする必要があります。

また、ソースコードを手元にいちいちダウンロードしてきてコンパイルするのは非常に面倒です。そこで下記のイメージ図のように`phpenv`と`php-build`を利用して複数バージョンのPHPをデバッグ用にコンパイルします。

図


## phpenv + php-build のインストール
公式リポジトリのインストール手順を参照してください。

[https://github.com/phpenv/phpenv](https://github.com/phpenv/phpenv)

## PHPのデバッグ用ビルド
ブログポストを作成済みです。
[phpenv+php-buildでのDebug用PHPのビルド](https://blog.hanhans.net/2019/10/14/phpenv-use-alt-name/)

## 確認
デバッグ実行を行うPCにおいて、PHPのビルドは完了したでしょうか？上手くインストール出来たかどうか、下記のように`phpenv`を使ってバージョンを切り替えつつ、確認してみましょう。

```
$ phpenv versions
  5.3.29
  5.4.45
  5.5.38
  5.6.40
  7.0.33
  7.1.30
  7.2.18
  7.3.1
  7.3.5
  7.3.6
  7.3.7
  7.3.9_debug
  7.4.0_debug
  7.4.1_debug
* 7.4.2_debug (set by /home/hanhan/.php-version)
  7.4snapshot
  7.4snapshot_debug
$ php -v
PHP 7.4.2 (cli) (built: Jan 26 2020 23:54:27) ( ZTS DEBUG )
Copyright (c) The PHP Group
Zend Engine v3.4.0, Copyright (c) Zend Technologies
    with Zend OPcache v7.4.2, Copyright (c), by Zend Technologies
    with Xdebug v2.9.1, Copyright (c) 2002-2020, by Derick Rethans
$ phpenv local 7.3.1
7.3.1
$ php -v
PHP 7.3.1 (cli) (built: Jun 19 2019 19:22:19) ( NTS )
Copyright (c) 1997-2018 The PHP Group
Zend Engine v3.3.1, Copyright (c) 1998-2018 Zend Technologies
    with Zend OPcache v7.3.1, Copyright (c) 1999-2018, by Zend Technologies
    with Xdebug v2.7.2, Copyright (c) 2002-2019, by Derick Rethans
```

`ZTS DEBUG`が表示されていれば、デバッグ用ビルドが成功しています。これで準備は完了です。