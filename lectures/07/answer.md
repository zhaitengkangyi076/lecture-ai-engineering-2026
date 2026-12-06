# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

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
- STEP 4 の `cloudfront_distribution_id`cloudfront_distribution_id = "E1PH8M5L83U24W"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
aws logs tail "/aws/lambda/$(terraform output -raw chat_lambda_function_name)" --since 10m \
  --filter-pattern '?"Using model" ?"Bedrock response" ?REPORT'
2026-12-06T02:41:51.217000+00:00 2026/12/06/[$LATEST]495891a9d7934b39807d4cb89bbd3309 Using model: us.amazon.nova-lite-v1:0
2026-12-06T02:41:54.525000+00:00 2026/12/06/[$LATEST]495891a9d7934b39807d4cb89bbd3309 Bedrock response: {"output": {"message": {"content": [{"text": "Amazon Cognito は、AWS (Amazon Web Services) が提供するユーザー管理サービスです。このサービスは、開発者がアプリケーションに安全な認証と認可機能を簡単に組み込むことを可能にします。以下に、Amazon Cognito の主要な機能と特徴をいくつか挙げます。\n\n### 主要機能\n\n1. **ユーザープール (User Pools)**:\n   - アプリケーションのユーザー管理機能を提供します。\n   - ユーザー登録、ログイン、パスワード管理、アカウント回復機能をサポートします。\n   - カスタム認証フロー、MFA (多要素認証)、フェデレーション認証 (Google、Facebook、Apple ID など) をサポートします。\n\n2. **アイデンティティプール (Identity Pools)**:\n   - AWS サービスへのアクセス制御を提供します。\n   - 認証済みのユーザーとゲストユーザーの両方に一意の AWS アイデンティティ ID を提供します。\n   - ユーザーが AWS サービス (例: S3、DynamoDB) にアクセスするための一時的なセキュリティクレデンシャルを発行します。\n\n3. **同期 (Sync)**:\n   - ユーザーデータの同期機能を提供します。\n   - 異なるデバイス間でユーザーデータを同期させることができます。\n\n4. **属性ベースのアクセス制御 (ABAC)**:\n   - ユーザー属性に基づいてリソースへのアクセスを制御します。\n\n### 特徴\n\n- **簡単な統合**: AWS の他のサービスと簡単に統合できるため、開発者の作業を効率化します。\n- **スケーラビリティ**: 世界中のユーザーに対応できるグローバルなサービスです。\n- **セキュリティ**: 高度なセキュリティ機能を提供し、データの保護に役立ちます。\n- **カスタマイズ性**: カスタム認証フローや属性ベースのアクセス制御など、柔軟な設定が可能です。\n\n### 用途\n\n- モバイルアプリケーションやウェブアプリケーションのユーザー認証と認可機能の実装\n- ゲストユーザーの管理\n- ユーザーデータの同期\n- セキュリティで保護された AWS サービスへのアクセス制御\n\nAmazon Cognito は、開発者がセキュリティ機能を自前で構築する代わりに、AWS の信頼性の高いサービスを利用できるようにするものです。"}], "role": "assistant"}}, "stopReason": "max_tokens", "usage": {"inputTokens": 10, "outputTokens": 512, "totalTokens": 522, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T02:41:54.538000+00:00 2026/12/06/[$LATEST]495891a9d7934b39807d4cb89bbd3309 REPORT RequestId: 4aed3cb6-2421-4fb0-afcb-f28d0c157fb0    Duration: 5189.48 ms    Billed Duration: 5558 ms Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 367.61 ms
```

- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 
- やったこと：
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
```text
動作：時刻「02:41:51」、使ったモデル「us.amazon.nova-lite-v1:0」、トークン数「"inputTokens": 10, "outputTokens": 512, "totalTokens": 522, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0」、実行時間「5189.48 ms」
公開範囲：画面の URLは知っていれば誰でも利用可能。API・サインアップは「terraform.tfvars」で指定したユーザー（メールアドレス）のみ。ログインしなければsimplechatが利用できない。 
構成：
■画面の配信（CDN）
aws_cloudfront_distribution.website
aws_cloudfront_origin_access_control.website
■画面ファイルの保存
aws_s3_bucket.website.bucket
■利用者の認証
aws_cognito_user.allowed[0]
aws_cognito_user_pool.chatbot
aws_cognito_user_pool_client.chatbot
■API の入口
aws_api_gateway_authorizer.cognito
■アプリの処理
aws_lambda_function.chat
aws_lambda_permission.api_gateway
■回答の生成
bedrock
■ログ
aws_cloudwatch_log_group.chat_lambda

月額試算：
※1 か月の質問数を例の通りに仮定（例：利用者 100 人 × 1 日 10 回 × 20 日 = 20,000 回）
■Bedrock
2.87USD（一度の出力が512。入力は初回は10だが2回目以降が出力分が追加されると想定して、一回当たり平均462として計算）
■lamda
0.35USD（（20,000リクエスト×0.0000002USD）＋ （10,368秒×0.00001667USD））
※1回のリクエスト当たり4.2秒。月20,000リクエストで約84,000秒。
　128MBなので1/8の時間しか利用していない計算。
■CloudFront
0USD（月20,000リクエストであれば月額料金でも無料となる。）
■API Gateway
■S3
■CloudWatch Logs

```
- AI ツールを使った箇所と、自分で確かめた範囲：利用料金のページの在処と計算方法があっているかの確認でAIを利用
- 気づき・疑問：Bedrockとlamdaの利用料金までは理解できたが、API Gatewayからリクエストの種別などがわからず料金の算出ができなかった。
  小さなシステムであれば低価格で公開できるのはわかったが、トークンやリクエスト数によって大きく変動しそうで予測が難しいと感じた。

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
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-【アカウントID】-us-east-1 を削除しました。
