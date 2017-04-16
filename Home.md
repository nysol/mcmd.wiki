# MCMD(エムコマンド): 大規模なCSVファイルを高速に扱うためのコマンド群
* [[ニュース|https://github.com/nysol/mcmd/wiki/Home/_edit#%E3%83%8B%E3%83%A5%E3%83%BC%E3%82%B9]]
* [[概要|https://github.com/nysol/mcmd/wiki/Home/_edit#%E6%A6%82%E8%A6%81]]
* [[インストール|https://github.com/nysol/mcmd/wiki/Home/_edit#%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB]]
* [[チュートリアル|https://github.com/nysol/mcmd/wiki/Home/_edit#%E3%83%81%E3%83%A5%E3%83%BC%E3%83%88%E3%83%AA%E3%82%A2%E3%83%AB]]

* [[参考文献|https://github.com/nysol/mcmd/wiki/Home/_edit#%E5%8F%82%E8%80%83%E6%96%87%E7%8C%AE]]
# ニュース
* 2017年4月: version 3.0 リリース (git hub対応)
# 概要
Mコマンド(MCMDとも表記する)とは、大規模表構造データ(CSV)を高速に処理する目的で開発されたコマンド群である。 MコマンドのMは、発案者である松田康之氏のイニシャルに拠っている。 Mコマンドは、単一の機能(例えば、並べ替えや表の結合など)に特化したコマンドを約80種類提供している。 全てのコマンドは共通して、標準入力からCSVデータを読み込み、標準出力に結果を書き込むだけの非常にシンプルな処理方式に従っている。 そして単一の機能を持ったコマンドをパイプによって接続することで多様な処理を実現する。Mコマンドを使えば、標準的なPCであっても、数億件規模のデータ処理が可能である。 Mコマンドの基本的な利用方法の習得にはさほど時間は必要とせず、集中的に取り組めば数週間でかなり自由にデータ加工ができるようになる。

# インストール
    $ autoreconf -i
    $ automake --add-mising
    $ ./configure
    $ make
    $ sudo make install

## 必要なライブラリ
* boost library
* lib2xml Library

# チュートリアル

# 参考文献

[nysol](http://www.nysol.jp)