# 影PHP勉強会Wiki

## 現在の目的
~~PHP本体のソースコードを、**誰もが読んで理解することが出来るようにする**ことが目的です。~~ (終了しました)  
PHP実行の仕組みを理解し、IOモデルを理解し、Swooleを完全に理解する

# 概要
PHPそれ自体は、C言語で書かれています。私達が普段使っているPHPは`C言語で書かれたPHPのソースコード`がコンパイルされて出来たものです。

「**C言語は、高級言語ではなく高級アセンブラ**」と言われたりもします。


PHPで書かれたソースコードは、PHPStormやVSCode、Vim、Emacsなどのエディタを使うことで比較的に楽に読んでいくことが出来ます。しかし、C言語で書かれたPHP本体のソースコードは、コンピューターを直接的に操作する記述が多く、PHPに比べて抽象度が低いため、どうしても記述が冗長で複雑になっています。


そのため、C言語をそのままテキストとして読むと、理解するのが難しいことが多く、とにかく時間がかかります。PHPのソースコードを読み始めた初期の頃は、とにかく分かりにくくても読み続けるという行動を取りました。とても効率が悪いです。

そこで本Wikiでは、「**PHPのソースコードを、デバッガーを使ってステップ実行しながら読む手順を紹介**」することで、PHPのソースコードを効率よく読み解いていく方法を記述します。

# 手順

本手順に従うことで、PHP-FPMで実行される場合のステップ実行、php-cliで実行される場合のステップ実行が行えるようになります。

1. [PHPソースコードを読む環境](https://github.com/hanhan1978/shadow-php/wiki/PHP%E3%82%BD%E3%83%BC%E3%82%B9%E3%82%B3%E3%83%BC%E3%83%89%E3%82%92%E8%AA%AD%E3%82%80%E7%92%B0%E5%A2%83)
1. [デバッグ用のPHPソースコードコンパイル](https://github.com/hanhan1978/shadow-php/wiki/%E3%83%87%E3%83%90%E3%83%83%E3%82%B0%E7%94%A8%E3%81%AEPHP%E3%82%BD%E3%83%BC%E3%82%B9%E3%82%B3%E3%83%BC%E3%83%89%E3%82%B3%E3%83%B3%E3%83%91%E3%82%A4%E3%83%AB)
1. [読み始める前に必要な事前知識](https://github.com/hanhan1978/shadow-php/wiki/%E8%AA%AD%E3%81%BF%E5%A7%8B%E3%82%81%E3%82%8B%E5%89%8D%E3%81%AB%E5%BF%85%E8%A6%81%E3%81%AA%E4%BA%8B%E5%89%8D%E7%9F%A5%E8%AD%98)
1. [GNU Debuggerを使ったデバッグ実行方法](https://github.com/hanhan1978/shadow-php/wiki/GNU-Debugger%E3%82%92%E4%BD%BF%E3%81%A3%E3%81%9F%E3%83%87%E3%83%90%E3%83%83%E3%82%B0%E5%AE%9F%E8%A1%8C%E6%96%B9%E6%B3%95)

## コンテナを使ったお手軽手順
[VSCodeとデバッグ用コンテナを使った簡単手順](https://github.com/hanhan1978/shadow-php/wiki/VSCode%E3%81%A8%E3%83%87%E3%83%90%E3%83%83%E3%82%B0%E7%94%A8%E3%82%B3%E3%83%B3%E3%83%86%E3%83%8A%E3%82%92%E4%BD%BF%E3%81%A3%E3%81%9F%E7%B0%A1%E5%8D%98%E6%89%8B%E9%A0%86)

# 参考情報

## Slides & Blogs
- [php-src の歩き方](https://www.slideshare.net/do_aki/phpsrc)
- [PHP による hello world 入門](http://tech.respect-pal.jp/php-helloworld/)
- [PHPでのデバッグ方法](https://techblog.yahoo.co.jp/tips/php/)
- [PHP AST徹底解説](https://www.slideshare.net/do_aki/php-ast)
- [PHPとSAPIとZend Engine3と](https://www.slideshare.net/do_aki/php-sapi-zendengine3)
- [ソースコードを読む技術 - Rubyソースコード完全解説 序章](http://i.loveruby.net/ja/rhg/book/intro.html)
- [[Into the php kernel] The execution process of Zend engine - Programmer Sought](https://www.programmersought.com/article/32014078078/)

## ブラウザから楽々読めるPHPソースコード(GNU GLOBALSを利用)
- [PHP7.3](https://src.hanhans.net/php73/)
- [PHP7.2](https://src.hanhans.net/php72/)
- [PHP5.5](https://src.hanhans.net/php55/)





## ソースリーディングに役立つ基本知識

- [PHPソースコードのマクロ解説](PHPソースコードのマクロ解説)