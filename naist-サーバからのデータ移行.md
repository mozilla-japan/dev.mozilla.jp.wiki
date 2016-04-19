naist に置かれているサーバからのデータ移行について解説する。

## TL;TR

* MySQL にある modest_wordpress という DB が本番データ
* WordPress で利用するテーブル名が変更になっているので修正が必要
* wp db import コマンドでインポートできる

## DB のダンプ

naist で動いている MySQL にある modest_wordpress が本番データである。これを mysqldump コマンドでダンプする。

~~~
$ mysqldump -u root -p modest_wordpress > modest.sql
~~~

上記コマンドを実行すると、MySQL の root のパスワード入力を求められる。結果は modest.sql に出力される。

## テーブル名の変更

naist のサーバで動作している WordPress では wp__ を接頭辞とするテーブルを利用しているが、
現行のものは wp_ と _ が 1 つ少ないものを接頭辞としている。

SQL ファイルを編集し、接頭辞を全て置き換える。

## データのインポート

データのインポートは mysql コマンドを直接利用しても良いが、[wp-cli](http://wp-cli.org/) を利用する。

以下のように db import コマンドを実行し、データをインポートする。

~~~
$ wp db import modest.sql
~~~

Wocker を利用している場合は、以下のように実行する。

~~~
$ wocker wp db import modest.sql
~~~
