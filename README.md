# HayatoIwasaki.github.io

`https://hayatoiwasaki.github.io/` で公開している開発者ページ。

| ファイル | 役割 |
| --- | --- |
| `index.html` | 公開中のアプリ一覧（アプリ名・一行説明・App Store・サポート・プライバシーポリシー） |
| `app-ads.txt` | AdMob の app-ads.txt（全アプリ共通） |

## app-ads.txt（全アプリ共通の置き場所）

`app-ads.txt` はこのリポジトリが全アプリ共通の置き場所。同じ AdMob アカウントのアプリはすべてここを使い、アプリごとに別の app-ads.txt は作らない。

AdMob は App Store の **マーケティング URL** のホスト名だけを見て、そのルートの `/app-ads.txt` を探す（パスは無視、サブドメインは 1 段まで、`www.` / `m.` は対象外）。サポート URL は見ない。

新しいアプリを出すとき:

1. ストアのマーケティング URL を `https://hayatoiwasaki.github.io/` にする。
   - App Store のマーケティング URL はバージョンごとの項目なので、新しいバージョンを提出するときに設定する。
2. `index.html` の一覧にアプリを追加する（公開後）。
3. AdMob の「アプリ」→ 対象アプリ →「app-ads.txt」タブで状態を確認する（「更新を確認」で再クロールを依頼できる。同じ app-ads.txt を使う全アプリの状態がまとめて更新される）。

AdMob のパブリッシャー ID が変わらない限り `app-ads.txt` は編集しない。行を消すと全アプリの広告配信に影響する。

出典（2026-12-05 確認）:
- https://support.google.com/admob/answer/9363762
- https://developers.google.com/admob/ios/app-ads
