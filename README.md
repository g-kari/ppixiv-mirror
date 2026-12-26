# ppixiv ミラー（GitHub運用版）

Pixiv の閲覧を強化するユーザースクリプト **ppixiv for Pixiv**（作者 ppixiv）を、自分の GitHub で改変・運用するために移したミラー。本体コードは原典（r259）のまま。

## 使い方

Tampermonkey が入ったブラウザで次の URL を開くとインストールできる：

https://raw.githubusercontent.com/g-kari/ppixiv-mirror/main/ppixiv.user.js

- ローダー（`ppixiv.user.js`）の `@require` をこのリポジトリの `builds/r259/ppixiv-main.user.js` に向けてある。本体ファイルは原典とバイト単位で同一（ローダーが固定している sha256 `58f4d0e2…` と一致することを確認済み）
- `@updateURL` / `@downloadURL` もこのリポジトリに向けてあるので、Tampermonkey の自動更新が GitHub から効く
- 改変するときは `builds/r259/ppixiv-main.user.js` を編集し、ローダーの `@version` と `@require` の `#sha256=` を新しい本体のハッシュに合わせて更新し、`@version` を上げて push する
- 注意： 本体はビルド済みバンドルなので、改変はバンドルの直接編集になる。ソースから作り直したい場合は原典リポジトリを参照。上流の新版（r260 以降）へは自動では追随しない

## ライセンスと原典

- 原典: ppixiv for Pixiv（作者 ppixiv）
  - ソース: https://github.com/ppixiv/ppixiv
  - 配布: https://ppixiv.org/latest/ppixiv.user.js
- ライセンス： 原典リポジトリの readme に「Portions under MIT/BSD license as listed in source. All other code is in the public domain.」と明記されている（一部はソース内に記載の MIT/BSD、それ以外はパブリックドメイン）。本ミラーはその条件のもとで公開する

## ファイル

- `ppixiv.user.js` — ローダー（更新元と @require をこのリポジトリに向けたもの）
- `builds/r259/ppixiv-main.user.js` — 本体 r259（原典のまま）
