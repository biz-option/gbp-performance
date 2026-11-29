# gbp-performance

Googleビジネスプロフィール(GBP)のパフォーマンスデータを取得して、DBに保存するバッチです。

## できること

- 全店舗の日次メトリクスを取得
- 全店舗の検索キーワードを月次で取得
- どちらも Cloud Run Job で定期実行(GCPリソースの作成は手動)

## セットアップ

```bash
npm install
cp .env.example .env      # 値は docs/infra.md を見て入力
npm run oauth:bootstrap   # 表示されたトークンを google_oauth_credentials テーブルに登録
```

DBテーブルは `docs/schema.sql` を手動で実行して作成します(`prisma migrate` は使いません)。

## コマンド

| コマンド | 内容 |
|---|---|
| `npm run fetch:daily-batch` | 全店舗の未取得日をまとめて取得 |
| `npm run fetch:search-keywords-batch` | 全店舗の未取得月のキーワードをまとめて取得 |
| `npm run fetch:one-day -- --location=<ID> --date=YYYY-MM-DD --account=<名前>` | 1店舗・1日分だけ取得(動作確認用) |
| `npm run fetch:search-keywords -- --location=<ID> --month=YYYY-MM --account=<名前>` | 1店舗・1か月分だけ取得(動作確認用) |

Googleのデータが確定するまで待つため、バッチは「5日前」までのデータを取得します。

## 関連ドキュメント

- `docs/infra.md`: インフラ構築、定期実行、ローカルでの確認手順
- `docs/schema.sql`: DBスキーマ
- `docs/data-portal-queries.sql`: Looker Studio 用のクエリ
