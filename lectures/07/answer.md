# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
Plan: 36 to add, 0 to change, 0 to destroy.

Changes to Outputs:
  + api_gateway_url            = (known after apply)
  + aws_account_id             = "230150029439"
  + aws_region                 = "us-east-1"
  + chat_api_endpoint          = (known after apply)
  + chat_lambda_function_name  = "simplechat-chat"
  + cloudfront_distribution_id = (known after apply)
  + cloudfront_url             = (known after apply)
  + model_id                   = "us.amazon.nova-lite-v1:0"
  + user_pool_client_id        = (known after apply)
  + user_pool_id               = (known after apply)
  + website_bucket_name        = (known after apply)

────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

Saved the plan to: day7.tfplan

To perform exactly these actions, run the following command to apply:
    terraform apply "day7.tfplan"
Releasing state lock. This may take a few moments...
@POWEREDCOM ➜ /workspaces/lecture-ai-engineering-2026/simplechat/terraform (lec07) $ 


- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```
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
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::801829805030:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }

```

- STEP 4 の apply の最後の行：
website_bucket_name = "simplechat-web-8993d9c85510a56086af5219d8"

- STEP 4 の `cloudfront_distribution_id`：
cloudfront_distribution_id = "E1H951E5Z7CBWU"

- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：
HTTP/2 401 

- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：
```
2026-12-06T05:31:03.282000+00:00 2026/12/06/[$LATEST]dd4a7e7292d2475d81419604d6a5ad16 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！再びお会いできて嬉しいです。今日は何か特別な計画や質問がありますか？お手伝いできることがあれば遠慮なく言ってくださいね。良い一日をお過ごしください！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 42, "outputTokens": 47, "totalTokens": 89, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}

2026-12-06T05:31:03.284000+00:00 2026/12/06/[$LATEST]dd4a7e7292d2475d81419604d6a5ad16 REPORT RequestId: 71552d13-d398-421d-ae07-7791e05c9fc1    Duration: 2579.63 ms    Billed Duration: 2904 ms Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 324.01 ms
```

- 気づき・疑問：
Terraformを使うことで、S3、CloudFront、API Gateway、Lambda、Cognito、Bedrockなど複数のAWSサービスをまとめて構築できることが分かった。また、`terraform plan` で作成されるリソースを事前に確認してからデプロイできる点が安心だと感じた。認証なしでAPIを呼び出すと401 Unauthorizedとなり、Cognitoによるアクセス制御が機能していることも確認できた。一方で、今回の構成では多くのAWSサービスが連携しているため、障害が発生した場合にどのサービスから確認するのが効率的かが気になった。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 /
- やったこと：
- やったこと：  
受講生専用のAWS環境へログインし、Bedrockの動作確認を行った後、TerraformのState保存用S3バケットを作成した。フロントエンドをビルドし、`terraform init`、`validate`、`plan`で設定内容と作成予定のリソースを確認してから、`terraform apply`でSimpleChatをAWSへ初回デプロイした。デプロイ後はCloudFrontの公開URL、Cognito認証、APIの401応答、実際のチャット応答を確認した。

- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
動作：SimpleChatをAWSへデプロイし、CloudFront経由の公開URLからチャットが正常に動作することを確認した。APIを認証なしで直接呼び出すと401 Unauthorizedとなり、Cognitoによる認証が有効であることも確認できた。
公開範囲：Webアプリ自体はインターネット上からアクセス可能だが、Amazon Cognitoによる認証を設定しており、許可されたユーザーのみチャット機能を利用できる。未認証でAPIへアクセスした場合は401 Unauthorizedとなることを確認した。
構成：フロントエンドがS3＋CloudFront、認証がCognito、APIがAPI Gateway、処理がLambda、生成AIがAmazon Bedrock、ログがCloudWatchである。Terraformでは36個のリソースが新規作成された。
月額試算：利用者100人が1日10回、月20日利用すると仮定し、月間20,000回の質問を想定した。
実測値（入力42 tokens、出力47 tokens、Lambda 128MB、実行時間2.904秒）を基に、無料利用枠を適用せず試算した。
Amazon Bedrockの推論料金は約0.28 USD、Lambdaは約0.13 USD、API Gatewayは約0.08 USDとなる。
さらにCloudFront、S3、CloudWatch Logsのリクエスト数・転送量・ログ量を概算して加えると、全体では約0.53 USD/月と見積もった。
実際の料金は、会話履歴によるトークン数や通信量、ログ量などによって変動する。

- AI ツールを使った箇所と、自分で確かめた範囲：
AIツールを使った箇所：Amazon BedrockのAmazon Nova Liteを利用し、チャットへの回答生成を行った。
自分で確かめた範囲：Webアプリへのアクセス、Cognito認証、チャット応答、未認証時に401 Unauthorizedとなること、CloudWatch LogsでBedrockの入出力トークン数とLambdaの実行時間・メモリ使用量を確認した。

- 気づき・疑問：
Terraformを使うことで、S3、CloudFront、API Gateway、Lambda、Cognitoなど複数のAWSサービスをまとめて構築できることが分かった。また、terraform planで作成されるリソースを事前に確認でき、未認証時に401 Unauthorizedとなることからアクセス制御も確認できた。一方で、複数のサービスを組み合わせた構成では、不具合が起きた際にどのサービスから確認すべきかが難しいと感じた。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->：未実施

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方と、戻した結果：

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->：未実施

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->：未実施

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

- 片付けの状況：済 / 
- `terraform destroy` の最後の行：
Destroy complete! Resources: 36 destroyed.

- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
バケット simplechat-tfstate-を削除しました。
