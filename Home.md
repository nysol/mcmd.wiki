# MCMD(エムコマンド): 大規模なCSVファイルを高速に扱うためのコマンド群
* [[ニュース|https://github.com/nysol/mcmd/wiki/Home/_edit#%E3%83%8B%E3%83%A5%E3%83%BC%E3%82%B9]]
* [[概要|https://github.com/nysol/mcmd/wiki/Home/_edit#%E6%A6%82%E8%A6%81]]
* [[インストール|https://github.com/nysol/mcmd/wiki/Home/_edit#%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB]]
* [[チュートリアル|https://github.com/nysol/mcmd/wiki/Home/_edit#%E3%83%81%E3%83%A5%E3%83%BC%E3%83%88%E3%83%AA%E3%82%A2%E3%83%AB]]

* [[参考資料|https://github.com/nysol/mcmd/wiki/Home/_edit#%E5%8F%82%E8%80%83%E6%96%87%E7%8C%AE]]
* [[謝辞|https://github.com/nysol/mcmd/wiki/Home/_edit#%E8%AC%9D%E8%BE%9E]]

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
簡単な例から始めよう。 MCMDをインストールしているのであれば、例に従ってコマンドラインに入力することで動作を確認してもらいたい。 まずはデータがなければ始まらない。 MCMDでは、多くの種類のデータセットを出力するためのmdataコマンドを備えている。 以下にその利用例を示す。 $で始まる行はコマンドラインでの入力を表し、その下に実行結果が示されている。 mdataコマンドは、データセットの種類を引数にとり、標準出力に内容を出力する。 以下の例では、標準出力の内容をリダイレクトしてman0.csvという名前のファイルに出力している。

    $ mdata man0 >man0.csv
    #END# mdata man0
    $ more man0.csv
    顧客,金額
    A,5200
    B,4000
    B,3500
    A,2000
    B,800
MCMDの全てのコマンドは、終了すれば#END#から始まるメッセージを出力する（エラー終了すると#ERROR#から始まるメッセージが出力される）。 また、moreはファイルの内容をページ送りで表示するコマンドであり、データの内容を示すために利用している。 

man0.csvデータを利用して、金額を顧客別に合計する例を以下に示す。 msumコマンドでは、man0.csvデータを読み込み(i=)、顧客項目を集計キーにして(k=)、金額項目を合計し(f=)、 結果を出力ファイルoutput.csvに書き込んでいる(0=)。 出力されたCSVの項目名「顧客」に"%0"が付いているが、これはmsumが内部で顧客項目に従って並べ替えをしたことを示すものであり特に気にする必要はない。

    $ msum k=顧客 f=金額 i=man0.csv o=output.csv
    #END# kgsum f=金額 i=man0.csv k=顧客 o=output1.csv; IN=5 OUT=2; 2017/04/16 21:35:08
    $ more output1.csv
    顧客%0,金額
    A,7200
    B,8300

もう少し複雑な例を示しておこう。 以下の例では、顧客別にどのような商品を何個購入したか、マトリックス形式で集計する。
#で始まる行はコメントであり入力する必要はない。

    $ mdata man1 >man1.csv
    #END# mdata man1
    $ more man1.csv
    顧客,日付,商品
    A,20130916,a
    A,20130916,c
    A,20130917,a
    A,20130917,e
    B,20130916,d
    B,20130917,a
    B,20130917,d
    B,20130917,f
    $ mcut f=顧客,商品 i=man1.csv o=xxa
    #END# kgcut f=顧客,商品 i=man1.csv o=xxa; IN=8 OUT=8; 2017/04/16 21:36:11
    $ more xxa
    顧客,商品
    A,a
    A,c
    A,a
    A,e
    B,d
    B,a
    B,d
    B,f
    # 顧客商品別に行数をカウントする。
    $ mcount k=顧客,商品 a=件数 i=xxa o=xxb
    #END# kgcount a=件数 i=xxa k=顧客,商品 o=xxb; IN=8 OUT=6; 2017/04/16 21:36:34
    $ more xxb
    顧客%0,商品%1,件数
    A,a,2
    A,c,1
    A,e,1
    B,a,1
    B,d,2
    B,f,1
    # 商品を項目にしたクロス集計を実行。購入されていない商品の個数は0にしている。
    $ mcross k=顧客 s=商品 f=件数 v=0 i=xxb o=xxc
    #END# kgcross f=件数 i=xxb k=顧客 o=xxc s=商品 v=0; IN=6 OUT=2; 2017/04/16 21:37:04
    $ more xxc
    顧客%0,fld,a,c,d,e,f
    A,件数,2,1,0,1,0
    B,件数,1,0,2,0,1
    # 余分な項目"fld"を除いている。
    $ mcut f=fld -r i=xxc o=output.csv
    #END# kgcut -r f=fld i=xxc o=output.csv; IN=2 OUT=2; 2017/04/16 21:37:55
    $ more output.csv
    顧客%0,a,c,d,e,f
    A,2,1,0,1,0
    B,1,0,2,0,1

以上の例では、各コマンドの結果をワークファイルファイル(xxa,xxb,xxc)に出力したが、パイプで連結することで、以下のようにワークファイルを使うことなく実行することが可能である。

    $ mdata man1 | mcut f=顧客,商品 | mcount k=顧客,商品 a=件数 | mcross k=顧客 s=商品 f=件数 v=0 | mcut f=fld -r o=output.csv
    #END# mdata man1
    #END# kgcut f=顧客,商品; IN=8 OUT=8; 2017/04/16 21:32:28
    #END# kgcount a=件数 k=顧客,商品; IN=8 OUT=6; 2017/04/16 21:32:28
    #END# kgcross f=件数 k=顧客 s=商品 v=0; IN=6 OUT=2; 2017/04/16 21:32:28
    #END# kgcut -r f=fld o=output.csv; IN=2 OUT=2; 2017/04/16 21:32:28
    $ more output.csv
    顧客%0,a,c,d,e,f
    A,2,1,0,1,0
    B,1,0,2,0,1

# 参考資料
## 論文
* 中原孝信,中元政一,羽室行信, ビッグデータ解析ツールNYSOL ―性能評価,並列処理,ビジネス応用ケース―, オペレーションズ・リサーチ, vol.61, No1, pp.11-18.
* Stephane Cheung, Masakazu Nakamoto, and Yukinobu Hamuro, "NYSOL: A User-Centric Framework for Knowledge Discovery in Big Data," International Journal of Knowledge Engineering vol. 1, no. 3, pp. 214-218, 2015.
## webサイト
* [[nysolのページ(nysol.jp)|http://www.nysol.jp]]
* [[nysolのビジネス対応のページ(nysol.biz)|http://www.nysol.biz/]]

## 謝辞
MCMDの開発の一部には以下に示す研究助成を受けている。
* JST CREST グラントナンバーJPMJCR1401
* 統計数理研究所平成27年度公募型共同利用一般研究 1・27-共研-1031
* JST ERATO 湊離散構造処理系プロジェクト
