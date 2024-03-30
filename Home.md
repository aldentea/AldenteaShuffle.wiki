あるでん茶式シャッフルの仕様を記しておきます。

# 概要
**あるでん茶式シャッフル**とは、以下を満たすことを目指して実装したシャッフル方式です。
1. 事前に予測したり操作したりすることが（事実上）不可能である。
1. 再現性があり、事後検証が可能である（手順にしたがえば誰がやっても同じ結果になる）。
1. [INBC（インターネットバックギャモンクラブ）](https://inbcgammon.wiki.fc2.com)の1日完結大会に適用可能である。

# 手順
具体的には以下の手順で行います。
1. 参加者リストをクローズし、ID昇順でソートしておきます。
    * 半角英字の大文字小文字を区別しないで並べるのを既定とします。
1. 指定時刻にクローズした（もしくはそれ以降にクローズした最初の）XRP Ledger（ブロックチェーン）のブロックのハッシュ値（Ledger hash）を取得します。
    * ブロックチェーンのブロックやハッシュ値は、[XRP Scanner](https://inbcgammon.wiki.fc2.com/jump/https/xrpscan.com)から参照することができます。
    * ハッシュ値は、事前予測不可能（かつ操作も事実上不可能？）な値です。
1. [RANDOM.ORG](https://inbcgammon.wiki.fc2.com/jump/https/www.random.org%2Fsequences%2F%3Fmode%3Dadvanced)で参加者人数のランダムな順列を取得します。その際に前項で取得したハッシュ値をランダムシード（persistent identifier）として与えます。
    * 256bitのハッシュ値を16進数として文字列化したものを使います（64字）。0-9A-Fを使用します。
1. 対戦表の1番から順に、（ソート後）参加者リスト上で順列の番号に対応する参加者を割り当てていきます。
    * 逆の方法（ソート後の参加者リストの上から順に、取得した順列の番号のところに入る）も可能ですが、プログラム的に処理しやすい本文の方法を既定とします。スプレッドシートを使う場合は「逆の方法」が処理しやすいかもしれませんので、そうする場合は予めその旨を明示しておきましょう。

# 適用例
たとえば以下のような参加者リストがあったとします（[第十五期INBCチャンピオンズカップ](https://inbcgammon.wiki.fc2.com/wiki/%E7%AC%AC%E5%8D%81%E4%BA%94%E6%9C%9FINBC%E3%83%81%E3%83%A3%E3%83%B3%E3%83%94%E3%82%AA%E3%83%B3%E3%82%BA%E3%82%AB%E3%83%83%E3%83%97)の参加者リストを単に例示の目的で使っているだけです）。これはすでにID順でソートされています。

    01tpate/0.1t
    aldentea/あるでん茶
    bgyoshi/中村
    Blandices4472/ブランディス
    buttersjp/バターズ
    everyroad/えぶり
    Gotween/Gotween
    ipetani/いぺ
    noni2020/のに
    shisuke/しすけ
    shun/shun
    Yonsen/Yonsen

ハッシュ値取得時刻として 2024年3月18日20:02:00（日本時間）と指定したとします。すると、次のXPR Ledgerブロックが該当します。 [https://xrpscan.com/ledger/86696900](https://inbcgammon.wiki.fc2.com/jump/https/xrpscan.com%2Fledger%2F86696900)
* index: 86696900
* Ledger Hash: D6186303A19F9ECE9E252964DC17AA1E3315C416182B33ACAAA333128840057C
* Closed on: Mar 18, 2024, 11:02:00 AM UTC （日本時間では2024年3月18日20:02:00）

RANDOM.ORGのNumbers→SequencesからAdvanced Optionを開き、「enter-id-here」のところに（D6186ではじまる）64桁のハッシュ値を入れます（範囲を1から12に設定する）。[その結果](https://inbcgammon.wiki.fc2.com/jump/https/www.random.org%2Fsequences%2F%3Fmin%3D1%26max%3D12%26col%3D1%26format%3Dhtml%26rnd%3Did.D6186303A19F9ECE9E252964DC17AA1E3315C416182B33ACAAA333128840057C)、「4 6 1 2 11 9 7 3 10 8 5 12」という順列が得られます。
対戦表の1番に、リストの4番目にいるブランディスさんが入ります。対戦表の2番に、リストの6番目にいるえぶりさんが入ります（以下略）。つまりシャッフル結果としては以下のようになります。

    Blandices4472/ブランディス
    everyroad/えぶり
    01tpate/0.1t
    aldentea/あるでん茶
    shun/shun
    noni2020/のに
    Gotween/Gotween
    bgyoshi/中村
    shisuke/しすけ
    ipetani/いぺ
    buttersjp/バターズ
    Yonsen/Yonsen