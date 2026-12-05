# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

### STEP 3 の plan の最後の行：
```text
Saved the plan to: day7.tfplan

To perform exactly these actions, run the following command to apply:
    terraform apply "day7.tfplan"
Releasing state lock. This may take a few moments...
```


###  STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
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

### STEP 4 の apply の最後の行：
- website_bucket_name = "simplechat-web-0f49330868374f2b74f83bdf14"

### STEP 4 の `cloudfront_distribution_id`：
- E2Y7NC6RFWY1EW

### STEP 5 のログイン前の API の結果（`curl` の 1 行目）：
- HTTP/2 401

### STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-04T22:08:40.375000+00:00 2026/12/04/[$LATEST]f71e56cdc92a46cfa65a64ff7b2e7a36 Using model: us.amazon.nova-lite-v1:0
2026-12-04T22:08:41.601000+00:00 2026/12/04/[$LATEST]f71e56cdc92a46cfa65a64ff7b2e7a36 Bedrock response: {"output": {"message": {"content": [{"text": "すみません、最新の情報は把握できていません。\n\n2021年10月現在、日本の内閣総理大臣は岸田 文雄（きしだ ふみお）氏です。しかし、最新の情報については、信頼できる情報源やニュースサイトを参照することをお勧めします。情報は常に変化する可能性があります。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 12, "outputTokens": 80, "totalTokens": 92, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-04T22:08:41.615000+00:00 2026/12/04/[$LATEST]f71e56cdc92a46cfa65a64ff7b2e7a36 REPORT RequestId: 3ee0bee8-d341-4fb2-8242-46c00b8ab0fb  Duration: 3130.26 ms    Billed Duration: 3531 ms        Memory Size: 128 MB  Max Memory Used: 90 MB   Init Duration: 400.32 ms
2026-12-04T22:09:30.726000+00:00 2026/12/04/[$LATEST]f71e56cdc92a46cfa65a64ff7b2e7a36 Using model: us.amazon.nova-lite-v1:0
2026-12-04T22:09:32.149000+00:00 2026/12/04/[$LATEST]f71e56cdc92a46cfa65a64ff7b2e7a36 Bedrock response: {"output": {"message": {"content": [{"text": "申し訳ありませんが、リアルタイムの気象情報は提供できません。東京の最新の天気予報については、信頼できる気象情報サイトや天気予報アプリを参照することをお勧めします。\n\n以下は一般的な方法です：\n\n1. **気象庁のウェブサイト**: 日本気象協会のウェブサイト（[https://www.jma.go.jp/](https://www.jma.go.jp/)）は、正確な気象情報を提供しています。\n\n2. **天気予報アプリ**: スマートフォンにインストールされた天気予報アプリ（例：Yahoo!天気・災害、Weather Underground、Tenki.jpなど）は、リアルタイムの天気予報を提供します。\n\n3. **ニュースサイト**: 主要なニュースサイト（例：NHKニュース、日本テレビ、毎日新聞など）も天気予報を掲載しています。\n\nこれらのリソースを利用することで、最新の東京の天気予報を確認することができます。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 105, "outputTokens": 210, "totalTokens": 315, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-04T22:09:32.154000+00:00 2026/12/04/[$LATEST]f71e56cdc92a46cfa65a64ff7b2e7a36 REPORT RequestId: 91ff3531-dcce-492c-bd1f-2059c9754009  Duration: 1429.05 ms    Billed Duration: 1430 ms        Memory Size: 128 MB  Max Memory Used: 90 MB
2026-12-04T22:10:11.273000+00:00 2026/12/04/[$LATEST]f71e56cdc92a46cfa65a64ff7b2e7a36 Using model: us.amazon.nova-lite-v1:0
2026-12-04T22:10:13.925000+00:00 2026/12/04/[$LATEST]f71e56cdc92a46cfa65a64ff7b2e7a36 Bedrock response: {"output": {"message": {"content": [{"text": "小泉 純一郎（こいずみ じゅんいちろう、1942年1月8日 - ）は、日本の政治家。自由民主党所属の元衆議院議員（12期）。第87・88・89代内閣総理大臣（2001年4月26日 - 2006年9月26日）。自民党総裁（第17代）、内閣官房長官、衆議院議長などを歴任。\n\n主な経歴：\n\n1. **生い立ち**: 神奈川県横須賀市出身。父は元首相の小泉純也。\n2. **政界入り**: 1969年、自民党の公認で第32回衆議院議員総選挙に初当選。\n3. **内閣総理大臣**: 2001年4月、自民党総裁に選出され、内閣総理大臣に就任。通称「小泉ジュンちゃんバブル」と呼ばれる経済改革を推進。\n4. **郵政民営化**: 2005年、郵政民営化法案を強行採決し、郵政民営化を実現。\n5. **退任**: 2006年9月、自民党総裁を退任し、内閣総理大臣を退任。\n6. **退任後**: 2009年8月の第45回衆議院議員総選挙で落選。2012年12月の第46回衆議院議員総選挙で復帰。\n\n小泉純一郎は、日本政治史上、その独特のリーダーシップと改革志向で大きな影響を与えた政治家として知られています。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 330, "outputTokens": 397, "totalTokens": 727, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-04T22:10:13.928000+00:00 2026/12/04/[$LATEST]f71e56cdc92a46cfa65a64ff7b2e7a36 REPORT RequestId: 56a97698-4121-46dd-9882-01b798b55a16  Duration: 2664.11 ms    Billed Duration: 2665 ms        Memory Size: 128 MB  Max Memory Used: 90 MB
```

### 気づき・疑問：

- 作業自体は、かなりおっかなびっくりでした。
- かなり能力は劣るようだが、自分専用のLLMがウェブで表示されたのは、刺激的でした。



## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

### どこまで進んだか：基礎 / 実装 / 発展1 / 発展2
- 基礎

### やったこと：





### 基礎の記録（動作・公開範囲・構成・月額試算。：

#### 動作：ログで確かめたこと（時刻、使ったモデル、トークン数、実行時間）

|時刻|2026年12月5日　07:08:40|
|:----|:----|
|使ったモデル|us.amazon.nova-lite-v1:0|
|トークン数|"inputTokens": 12,<br> "outputTokens": 80|
|実行時間|Duration: 3130.26 ms|


#### 公開範囲：画面の URL・API・サインアップを、誰が使えるか。ログインしないと何ができないか

|画面の URLを、誰が使えるか。|URLを知っているだけではチャット機能を利用できず、登録済みの利用者としてログインする必要がある。|
|:----|:----|
|APIを、誰が使えるか。|APIを直接呼び出しても、認証トークンがなければ401（認証エラー）となる。|
|サインアップを、誰が使えるか。|メールアドレス・パスワードを入力することで、利用可能となる。|
|ログインしないと何ができないか|上記のような処理が必要で、各手続きが必要となる。|




#### 構成：「演習で作るアプリ」の表の役割が、どのリソースにあたるか（terraform state list で一覧を表示できます）

```text
terraform state list　で以下が表示された。

data.archive_file.chat_lambda
data.aws_caller_identity.current
data.aws_cloudfront_cache_policy.caching_optimized
data.aws_cloudfront_response_headers_policy.security_headers
data.aws_iam_policy_document.chat_lambda_bedrock
data.aws_iam_policy_document.lambda_assume_role
data.aws_iam_policy_document.website_bucket
data.aws_region.current
aws_api_gateway_authorizer.cognito
aws_api_gateway_deployment.chatbot
aws_api_gateway_gateway_response.cors["DEFAULT_4XX"]
aws_api_gateway_gateway_response.cors["DEFAULT_5XX"]
aws_api_gateway_integration.chat_post
aws_api_gateway_integration.options["chat"]
aws_api_gateway_integration.options["root"]
aws_api_gateway_integration_response.options["chat"]
aws_api_gateway_integration_response.options["root"]
aws_api_gateway_method.chat_post
aws_api_gateway_method.options["chat"]
aws_api_gateway_method.options["root"]
aws_api_gateway_method_response.options["chat"]
aws_api_gateway_method_response.options["root"]
aws_api_gateway_resource.chat
aws_api_gateway_rest_api.chatbot
aws_api_gateway_stage.prod
aws_cloudfront_distribution.website
aws_cloudfront_origin_access_control.website
aws_cloudwatch_log_group.chat_lambda
aws_cognito_user.allowed[0]
aws_cognito_user_pool.chatbot
aws_cognito_user_pool_client.chatbot
aws_iam_role.chat_lambda
aws_iam_role_policy.chat_lambda_bedrock
aws_iam_role_policy_attachment.chat_lambda_basic
aws_lambda_function.chat
aws_lambda_permission.api_gateway
aws_s3_bucket.website
aws_s3_bucket_cors_configuration.website
aws_s3_bucket_policy.website
aws_s3_bucket_public_access_block.website
aws_s3_object.config_js
aws_s3_object.frontend["assets/index-CcxwEGk7.css"]
aws_s3_object.frontend["assets/index-Y9S7VBKr.js"]
aws_s3_object.index_html
```


#### 月額試算

|1 か月の質問数を仮定|利用者 100 人 × 1 日 10 回 × 20 日 = 20,000 回|
|:----|:----|
|1 回あたりの入力のトークン数|inputTokens": 12<br>1 回あたりの出力のトークン数	"outputTokens": 80<br>使ったモデル（us.amazon.nova-lite-v1:0）の入力の単価	"Price per 1M input tokens<br>USD 0.06|
|使ったモデル（us.amazon.nova-lite-v1:0）の出力の単価|Price per 1M output tokens<br>USD 0.24|
|推論の月額|0.3984|


### AI ツールを使った箇所と、自分で確かめた範囲：

- 演習は、講座の録画を見直して、なんとか作業が出来ました。
- 宿題は、「日本語が通じない」ので、Quriに何度か問い合わせをしました。その後、自分で考えた結果についても、Quriで確認し、回答を見直した個所もあります。


### 気づき・疑問：

- AWS を利用する機会を与えて下さり、ありがとうございます。まさか、自分専用のLLMが作れるとは思いませんでした。
- しかも、見積もった月額料金は思いのほか安く感じました。problem.md に記載の通り、他にも利用料金が掛かるので、個人で使うには敷居が高いのは間違いありませんが、初めての経験に感謝します。
- 作成したLLMの情報はかなり古め？ ChatGPT が出始めた当初はこんな感じだったのか？…その時はあのUIに感激してしまったのですが、当時に戻って、同じような質問をしてみたいと感じました。


## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済 / 後で行う（予定の時期：　　）


- `terraform destroy` の最後の行：


- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：



