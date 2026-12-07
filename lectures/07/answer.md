# 第7回 解答

## 演習

* STEP 3 の plan の最後の行：`Plan: 36 to add, 0 to change, 0 to destroy.`
* STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック：

```hcl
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

* STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
* STEP 4 の `cloudfront_distribution_id`：`E25QVCPYFA0HNC`
* STEP 5 のログイン前の API の結果：`HTTP/2 401`
* STEP 5 の Lambda のログ：

```text
2026-12-07T02:41:22Z Using model: us.amazon.nova-lite-v1:0
2026-12-07T02:41:23Z Bedrock response usage: inputTokens=1, outputTokens=77, totalTokens=78
2026-12-07T02:41:23Z REPORT: Duration=2905.95 ms, Billed Duration=3283 ms, Memory Size=128 MB, Max Memory Used=90 MB
```

* 気づき・疑問：ログイン後にチャットの回答が返り、未ログインのAPIアクセスは401で拒否されることを確認した。CloudWatch Logsからモデル、トークン数、実行時間を確認できた。

## 宿題

* どこまで進んだか：実装まで（基礎・実装）
* やったこと：Terraformでチャットアプリをデプロイし、ログイン後の回答、未ログイン時の401、Lambdaのログを確認した。続けてモデルIDをNova LiteからNova Microへ一時変更し、同じ質問への回答を比較した後、Nova Liteに戻した。
* 基礎の記録（動作・公開範囲・構成・月額試算）：

  * **動作**：Nova Liteで `Hello` を送ると回答が返った。初回ログでは入力1・出力77トークン、実行時間2905.95 msだった。未ログインのAPI呼び出しはHTTP/2 401だった。
  * **公開範囲**：ログインできるのは `allowed_emails` に設定したメールアドレスのユーザー。サインアップ機能はなく、APIはCognito認証が必要。画面の公開URLは記載しない。
  * **構成**：
    * 画面配信：CloudFront（`aws_cloudfront_distribution.website`）
    * 画面ファイル：S3（`aws_s3_bucket.website`、`aws_s3_object.frontend` など）
    * 認証：Cognito（`aws_cognito_user_pool.chatbot`、client、user）
    * API入口：API Gateway（REST API、authorizer、method、integration、stage など）
    * アプリ処理：Lambda（`aws_lambda_function.chat`）
    * Bedrockの呼び出し権限：IAM（`aws_iam_role_policy.chat_lambda_bedrock`）
    * ログ：CloudWatch Logs（`aws_cloudwatch_log_group.chat_lambda`）
  * **月額試算（推論のみ）**：教材の例に合わせ、月20,000質問（利用者100人 × 1日10回 × 20日）と仮定した。今回のログの1質問あたり入力1・出力77トークン、Nova Liteの入力単価$0.06・出力単価$0.24／100万トークンを使うと、`20,000 × (1 × $0.06 + 77 × $0.24) ÷ 1,000,000 = 約$0.37／月`。これは今回の `Hello` 1回分を使った概算で、実際の質問や会話履歴によって変わる。Lambdaなど他のAWSサービスの料金は含めない。料金参照：<https://aws.amazon.com/bedrock/pricing/>、<https://aws.amazon.com/blogs/migration-and-modernization/migrate-your-ai-workloads-to-amazon-bedrock-with-aws-transform/>
* AIツールを使った箇所と、自分で確かめた範囲：ChatGPTをコマンドの確認、結果の整理、料金試算に使用した。AWSへのログイン、Terraformのplan/apply、ブラウザでの動作確認、curl、CloudWatch Logsの取得は自分で実行した。
* 気づき・疑問：認証後のチャットと未認証APIの拒否を別々に確認できた。Nova Microへの変更では同じ `Hello` に対し出力40トークン・実行時間2453.05 msとなり、Nova Liteでは出力77トークン・2905.95 msだった。ただし、各モデル1回の結果なので、一般的な品質や速度の差とは断定できない。

### 実装の記録

* 変更したところと理由：`terraform.tfvars` の `model_id` を `us.amazon.nova-lite-v1:0` から `us.amazon.nova-micro-v1:0` に変更した。モデルを変えた場合の差分と応答を確認するため。
* plan の差分（最後の行と、変わるリソース）：`Plan: 0 to add, 1 to change, 0 to destroy.`。`aws_lambda_function.chat` がin-place更新となり、環境変数 `MODEL_ID` だけがNova LiteからNova Microへ変わった。
* 変更の前後の結果（同じ質問での違い）：同じ `Hello` を送信。Nova Liteは入力1・出力77トークン、Duration 2905.95 ms。Nova Microは入力1・出力40トークン、Duration 2453.05 ms。どちらも回答が返った。
* 戻し方と、戻した結果：`terraform.tfvars` の `model_id` をNova Liteに戻してplanを確認し、Lambdaのin-place更新をapplyした。画面で再度回答が返り、ログの `Using model:` が `us.amazon.nova-lite-v1:0` に戻った。復元後のログは入力1・出力69トークン、Duration 2790.39 ms。

### 発展1の記録

* 未着手（今回は実装まで）

### 発展2の記録

* 未着手（今回は実装まで）

## 片付け

* 片付けの状況：後で行う（提出後に実施予定。現時点では未実施）
* `terraform destroy` の最後の行：未実施
* state用バケットの削除：未実施