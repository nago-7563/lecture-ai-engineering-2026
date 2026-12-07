# 第7回 解答

## 演習

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
  # aws_lambda_function.chat will be created
  + resource "aws_lambda_function" "chat" {
      + architectures                  = (known after apply)
      + arn                            = (known after apply)
      + code_sha256                    = (known after apply)
      + filename                       = "./.build/chat_lambda.zip"
      + function_name                  = "simplechat-chat"
      + handler                        = "index.lambda_handler"
      + id                             = (known after apply)
      + invoke_arn                     = (known after apply)
      + last_modified                  = (known after apply)
      + memory_size                    = 128
      + package_type                   = "Zip"
      + publish                        = false
      + qualified_arn                  = (known after apply)
      + qualified_invoke_arn           = (known after apply)
      + region                         = "us-east-1"
      + reserved_concurrent_executions = -1
      + response_streaming_invoke_arn  = (known after apply)
      + role                           = (known after apply)
      + runtime                        = "python3.14"
      + signing_job_arn                = (known after apply)
      + signing_profile_version_arn    = (known after apply)
      + skip_destroy                   = false
      + source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
      + source_code_size               = (known after apply)
      + tags_all                       = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + timeout                        = 30
      + version                        = (known after apply)

      + environment {
          + variables = {
              + "MODEL_ID"                = "us.amazon.nova-lite-v1:0"
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：E19LYEVJ8P270F
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-07T07:08:10.538000+00:00 2026/12/07/[$LATEST]6e39e703a02a429d8bf4e40d2a50cd48 Using model: us.amazon.nova-lite-v1:0
2026-12-07T07:08:11.432000+00:00 2026/12/07/[$LATEST]6e39e703a02a429d8bf4e40d2a50cd48 Bedrock response: {"output": {"message": {"content": [{"text": "AWS Lambda は、Amazon Web Services (AWS) が提供するサーバーレスコンピューティングサービスで、ユーザーはコードを実行するサーバーを管理することなく、特定のイベントに応じてコードを実行できます。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 10, "outputTokens": 51, "totalTokens": 61, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T07:08:11.439000+00:00 2026/12/07/[$LATEST]6e39e703a02a429d8bf4e40d2a50cd48 REPORT RequestId: 683a1556-faea-4354-8197-4559f0617635       Duration: 2563.52 ms    Billed Duration: 2867 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 303.03 ms
```

- 気づき・疑問：仮パスワードのメールではログインできず、`admin-set-user-password` でパスワードを設定し直してログインした。トークンなしの API は API Gateway の Cognito オーソライザーで 401 になり、Lambda まで届かない（Lambda のログにも残らない）ことを確認した。初回は Init Duration 303 ms のコールドスタートがあり、全体の Duration 2.5 秒の大半は Bedrock の応答待ちだった。

## 宿題

- どこまで進んだか：基礎
- やったこと：simplechat を Terraform で自分の AWS アカウントにデプロイし、ログイン・質問・トークンなしでの 401・Lambda のログを確認した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：2026-12-07 16:08（JST）に Nova Lite（us.amazon.nova-lite-v1:0）で 1 回質問。usage は入力 10 トークン・出力 51 トークン（合計 61）、stopReason は end_turn。REPORT は Duration 2563.52 ms（課金 2867 ms）、Init Duration 303.03 ms（コールドスタート）、Max Memory Used 90 MB / 128 MB。
  - 公開範囲：
    - 画面（CloudFront）の静的ファイルは URL を知っていれば誰でも取得できるが、サインアップは無効（`allow_admin_create_user_only = true`）。ログインできるのは `allowed_emails` に書いて Terraform が作った自分のアカウントだけ。
    - API の `POST /chat` は Cognito の ID トークンが必要で、トークンなしでは 401（確認済み）。`OPTIONS`（CORS の事前確認）だけは認証なし。
    - S3 バケットは公開アクセスをすべてブロックしており、OAC 経由で CloudFront からしか読めない。Lambda は API Gateway からしか呼べない。
    - ログインしないと、チャットの送信（Bedrock の呼び出し）は一切できない。
  - 構成（`terraform state list` で確認）：
    - 画面の配信：`aws_cloudfront_distribution.website` ＋ `aws_s3_bucket.website`（`aws_cloudfront_origin_access_control.website`、`aws_s3_object` の index.html / assets / config.js）
    - 認証：`aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed`
    - API：`aws_api_gateway_rest_api.chatbot`（`/chat` の POST、`aws_api_gateway_authorizer.cognito`、stage `prod`）
    - 処理：`aws_lambda_function.chat` ＋ `aws_iam_role.chat_lambda`（`bedrock:InvokeModel` の権限）
    - LLM：Amazon Bedrock の Nova Lite（Terraform のリソースではなく、IAM の権限と環境変数 `MODEL_ID` で指定）
    - ログ：`aws_cloudwatch_log_group.chat_lambda`（保持 7 日）
  - 月額試算：
    - 前提：利用者 100 人 × 1 日 10 回 × 20 日 ＝ 月 20,000 回。1 回は STEP 5 のログと同じ入力 10・出力 51 トークン。単価は Nova Lite（us-east-1、オンデマンド）で入力 $0.06・出力 $0.24（100 万トークンあたり）。
    - 推論の月額 ＝ 20,000 ×（10 × 0.06/1M ＋ 51 × 0.24/1M）＝ 20,000 × $0.00001284 ≒ 約 $0.26/月
    - 会話を続けると履歴が入力に積み上がる。1 回の平均を入力 500・出力 200 トークンと仮定すると、20,000 ×（500 × 0.06/1M ＋ 200 × 0.24/1M）≒ 約 $1.56/月。
    - 推論以外の概算（無料枠を引く前、要確認）：Lambda はリクエスト $0.004 ＋ 実行 128 MB × 約 2.9 秒 × 20,000 回 ≒ $0.12、API Gateway（REST）は 20,000 回 × $3.5/100 万 ≒ $0.07、CloudFront・S3・CloudWatch Logs は数セント程度。合計しても月 $1 未満で、推論よりも周辺サービスの費用が同程度以上になりうる。
- AI ツールを使った箇所と、自分で確かめた範囲：手順の確認、plan の読み方、記録の下書きに Claude を使った。plan の件数と Lambda の設定、apply の結果、ログイン、401、ログの内容は、自分のターミナルとブラウザで確かめた。
- 気づき・疑問：Nova Lite は安く、この規模では推論費が月 1 ドル未満だった。モデルを Claude Opus などに変えると単価が数十倍になるため、モデル選択が費用を最も大きく左右すると感じた。

### 実装 の記録

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方と、戻した結果：

### 発展1 の記録

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

### 発展2 の記録

- 2-1 判断の基準（Green を出す前に決めたもの）：
- 2-1 Green の変更：
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
- 2-1 切り替えたか、切り戻したか、その理由：
- 2-1 切り戻しにかかった時間：
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
- 2-2 使った AI と、指示（貼り付け）：
- 2-2 ① デプロイの報告と、自分の判断：
- 2-2 ② カナリアの状況の報告と、自分の判断：
- 2-2 ③ 切り替えの報告と、自分の判断：
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

## 片付け

- 片付けの状況：済
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。