# 要件

1. パスワードハッシュ専用のハッシュ方式を使うようにする
1. 既存のパスワードもデータ変換で新方式同等のセキュリティがえられるようにする。
1. できればBlue-greenデプロイメントなどでサーバ停止をせずに新バージョン移行が可能な方式
1. 今後新しいハッシュ方式を導入するときも、同様に3の形で移行が可能にする
1. Personium全体をApache 2ライセンスで再配布可能な状態を維持する

# 設計
1. 新たに導入するハッシュ方式はScryptまたはBcrypt(要件1,5対応)とする
1. ハッシュ値とともにハッシュ方式もAccountの内部データに持たせる。（要件3,4対応）
1. ハッシュ方式として、現行のハッシュに新ハッシュをさらにかける方式もサポートする（要件2対応）

||hash_method|salt|アルゴリズム|
|:--|:--|:--|:--|
|a|なし|現行（ユニット設定固定値）|現行（SHA256）|
|b|Scrypt|Scrypt内包|Scrypt|
|d|legacy-Scrypt|1段目現行, 2段目 Scrypt内包|1段目現行、2段目SHA512|
|c|ARGON2id|accountのuuid|ARGON2id|
|e|SHA512-argon2id|1段目現行, 2段目 account uuid|1段目現行、2段目argon2id|

## 段階導入

1. （現行）aのみ対応
1. b, dの対応を追加。新たに作られるAccountはbを採用。認証時はa,dも対応
1. c, eに対応を追加。新たに作られるAccountはcを採用。認証時は他にも対応
1. a, d 対応を廃止（データ非互換発生）

# 効果

1. パスワードの総当たりに1回成功すれば同一ユニット上の全Accountのパスワードがわかる状態がなくなる
1. （GPGPUを使ったりした）総当たり攻撃への耐性が高まる
1. 新方式でhashが書かれたAccountについては、Cell エクスポート＋インポートでユニットをまたいだときにパスワードが使えなくなる問題が解消


# 実装

https://github.com/personium/personium-core/blob/7c15227cf66c9c5002023d1c5de855c8dafc36d2/src/main/java/io/personium/core/auth/AuthUtils.java#L59

余談：　よく見たらDC0(2009年ごろにRuby on RailsでつくっていたPersoniumのVersion 0)とのデータ互換性に配慮したような旨のコメントが書いてある。（英語が変だけど）
