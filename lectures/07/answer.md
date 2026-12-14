# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：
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

```text

```

- STEP 4 の apply の最後の行：
Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：
E17NAGD1U7HCYM
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：
curl -i -X POST "$(terraform output -raw chat_api_endpoint)" \
  -H 'Content-Type: application/json' \
  -d '{"message":"hello","conversationHistory":[]}'
HTTP/2 401 
content-type: application/json
content-length: 26
date: Mon, 14 Dec 2026 01:04:51 GMT
x-amz-apigw-id: IWcMDHShIAMEYRw=
x-amzn-requestid: 14babb5b-eec4-40bf-862e-e6860fb970ad
access-control-allow-origin: *
access-control-allow-headers: Content-Type,X-Amz-Date,Authorization,X-Api-Key,X-Amz-Security-Token
x-amzn-errortype: UnauthorizedException
x-cache: Error from cloudfront
via: 1.1 1c89bbc9839cbf0ab30d03c59da342a2.cloudfront.net (CloudFront)
x-amz-cf-pop: BRU51-P1
x-amz-cf-id: 5fDyqPx8lJxPR37sYOfMYNrOZ9HzUr4S6vcezQf1LihmtOBhD_UD8w==
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：
aws logs tail "/aws/lambda/$(terraform output -raw chat_lambda_function_name)" --since 10m \
  --filter-pattern '?"Using model" ?"Bedrock response" ?REPORT'
2026-12-14T01:04:10.561000+00:00 2026/12/14/[$LATEST]cdf85b2a49704563a12bf4426f5b4a17 Using model: us.amazon.nova-lite-v1:0
2026-12-14T01:04:11.763000+00:00 2026/12/14/[$LATEST]cdf85b2a49704563a12bf4426f5b4a17 Bedrock response: {"output": {"message": {"content": [{"text": "Hello! How can I assist you today? If you have any questions or need information on a specific topic, feel free to let me know. Whether it's about science, technology, history, or anything else, I'm here to help. If you're looking for recommendations on books, movies, or even recipes, I can provide suggestions based on your interests. Just share what you're curious about, and let's explore it together!"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 1, "outputTokens": 94, "totalTokens": 95, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-14T01:04:11.782000+00:00 2026/12/14/[$LATEST]cdf85b2a49704563a12bf4426f5b4a17 REPORT RequestId: ecc40eb1-d182-4b80-ad73-cc2818515ce3    Duration: 3000.57 ms    Billed Duration: 3362 ms        Memory Size: 128 MB      Max Memory Used: 90 MB  Init Duration: 361.35 ms

```text

```

- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：STEP 4 で Terraform のリソース 36 個を作成し、STEP 5 でログイン前の API 応答と Lambda の実行ログを確認した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：2026-12-14 01:04 UTC に `us.amazon.nova-lite-v1:0` で実行。`usage` は入力 1、出力 94、合計 95 トークン。Lambda の `Duration` は 3000.57 ms、`Billed Duration` は 3362 ms、`Init Duration` は 361.35 ms。
  - 公開範囲：ログイン前の API 呼び出しは `HTTP/2 401 Unauthorized`。`problem.md` の説明では、ログインした利用者のみ利用でき、Create Account タブはなく、`allowed_emails` にないアドレスはサインアップ・ログインできない。画面 URL は課題の注意に従い記載しない。画面の利用可否は実機で未確認。
  - 構成：STEP 4 で 36 リソースを作成。Terraform 定義上、画面配信は `aws_cloudfront_distribution.website`、画面ファイルは `aws_s3_bucket.website` と `aws_s3_object.frontend` / `index_html` / `config_js`、認証は `aws_cognito_user_pool.chatbot` / `aws_cognito_user_pool_client.chatbot` / `aws_cognito_user.allowed`、API は `aws_api_gateway_rest_api.chatbot`、処理は `aws_lambda_function.chat`、モデル呼び出し権限は `aws_iam_role_policy.chat_lambda_bedrock`、ログは `aws_cloudwatch_log_group.chat_lambda`。CloudFront distribution ID は `E17NAGD1U7HCYM`。`terraform state list` の実行結果は未記録のため、上記は Terraform 定義から確認したリソース名。
  - 月額試算：例の前提として 100 人 × 1 日 10 回 × 20 日 = 月 20,000 回とする。ログの 1 回分（入力 1、出力 94 トークン）が毎回同じと仮定すると、月間は入力 20,000、出力 1,880,000 トークン。推論費用は `20,000 × (入力単価 × 1 + 出力単価 × 94)`（単価が 100 万トークンあたりの場合は 1,000,000 で割る）。料金ページで単価を確認していないため金額は未算出。会話を続ける場合は入力トークンが増える。Lambda・API Gateway・CloudFront・S3・CloudWatch Logs の料金は含まず、無料利用枠を差し引く前の試算とする。
- AI ツールを使った箇所と、自分で確かめた範囲：Copilot を使って基礎の記録を整理した。既存のログ・記録と `problem.md` の説明に照合した。`terraform state list` の実行結果と Bedrock の単価は未確認。
- 気づき・疑問：ログイン前の 401 は API Gateway が認証で拒否した結果で、Lambda のログが出るのは認証後のリクエスト。ログの入力 1 トークンは「hello」の 1 回分なので、会話を続けた場合の費用はこの試算より増える。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方と、戻した結果：

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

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

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済 
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
バケット simplechat-tfstate-*-us-east-1 を削除しました。
