# 管理コンソール
* Webブラウザで下記にアクセスする(アクセス権限のあるアカウントでログインする必要あり)
    * 開発用: https://console.cloud.google.com/home/dashboard?project=shimada-taisai-dev
    * 本番用: https://console.cloud.google.com/home/dashboard?project=shimada-taisai

# GAEへのデプロイ
* 注意事項)デプロイすると ディレクトリ/tmp内は初期化される
```
> gcloud app deploy --project <プロジェクトID> --version <バージョンID> [--no-promte]
```
* プロジェクトID: 以下のいずれか
    * shimada-taisai-dev
    * shimada-taisai
* バージョンID: (**ルール未定**)
* no-promote: トラフィックを割り当てない時に指定する

# cronジョブ
* 定期実行ジョブをcron.yamlで定義する
* 詳細については「[App Engineドキュメント - cron.yaml を使用したジョブのスケジューリング](https://cloud.google.com/appengine/docs/flexible/nodejs/scheduling-jobs-with-cron-yaml?hl=ja#deleting_cron_jobs)」を参照
## cronジョブのアップロード
```
> gcloud app deploy cron.yaml
```
## cronジョブの削除
* cron.yamlの内容を"cron:"のみに更新してアップロードする
