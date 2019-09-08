# GAEへのデプロイ
```
> gcloud app deploy --project <プロジェクトID> --version <バージョンID> [--no-promte]
```
* プロジェクトID: 以下のいずれか
    * shimada-taisai-dev
    * shimada-taisai
* バージョンID: (**ルール未定**)
* no-promote: トラフィックを割り当てない時に指定する