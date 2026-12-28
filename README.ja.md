# CampLog

[English](README.md) · [ライセンス](LICENSE)

キャンプの日付や天気と一緒に、持っていった道具や次回へのメモを残せます。一度登録した装備は別の記録でも選べます。

![架空のキャンプ場Emberleaf Hollowで使ったテントとランタン、次回は長いペグを2本持つというメモ](docs/camp.svg)

## 架空の記録を作る

デモに環境変数ファイルは不要です。シェルでも下記の2変数を未設定にして、リポジトリ直下で実行します。

```sh
npm ci
npm run dev
```

1. http://localhost:3000 を開き、[英語版のデモ用ログイン情報](README.md#demo-mode)を使います。外部アカウントは不要です。
2. 装備に「Pine tent」と「Glow lantern」を登録します。カテゴリはそれぞれ Tent と Lighting です。
3. 新しい記録にタイトル「秋の一泊」、場所「Emberleaf Hollow」、日付「2026-09-18」を入力します。天気は Sunny、サイトは Sectioned を選びます。
4. 登録した2点を選択し、「次回は長いペグを2本持つ」とメモして保存します。

図は架空の入力例です。位置情報や写真は不要です。

## 保存先と制約

デモはブラウザの localStorage に保存します。サイトデータを消すと記録も消えます。添付データは保存容量を消費し、デモのパスワードも平文で保存されます。実際のパスワードや個人情報は入力しないでください。

## 任意のSupabase接続

リポジトリ直下に `.env.local` を手動で作成し、下記のダミー値を両方とも置き換えてから `npm run dev` を起動または再起動します。両方に値があるとダミーでも接続モードに切り替わり、片方でも空ならデモになります。

```dotenv
NEXT_PUBLIC_SUPABASE_URL=https://example.invalid
NEXT_PUBLIC_SUPABASE_ANON_KEY=dummy-anon-key
```

Supabaseを使う場合は[セットアップ手順](README.md#supabase-rollout)を確認してください。認証、データベース、添付の保存先が切り替わります。PWAの確認には[本番ビルド](README.md#pwa)が必要です。
