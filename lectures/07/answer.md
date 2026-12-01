# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：`Plan: 36 to add, 0 to change, 0 to destroy.`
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
      + source_code_hash               = "wLaoooYIl62rRhr3LpcUN2ME5TSAPDCbkJJ6kz9TmP8="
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

- STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：`E2BTHV9PTJITB`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/1.1 401 Unauthorized`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：画面からログインし、「あなたは、どのモデルですか？」と質問したときのログである。

```text
2026-12-01T11:59:15.863000+00:00 2026/12/01/[1]3c36bcf62a2e4848ae71137eefe26133 Using model: us.amazon.nova-lite-v1:0
2026-12-01T11:59:17.042000+00:00 2026/12/01/[1]3c36bcf62a2e4848ae71137eefe26133 Bedrock response: {"output": {"message": {"content": [{"text": "私はOpen Assistant です。オープンソースの人工知能アシスタントモデルです。具体的には、自然言語処理技術を使用して、人間の言語を理解し、回答を提供することができます。オープンアシスタントは、コミュニティの貢献によって開発・改善が進められており、誰でも参加してモデルの向上に協力することができます。オープンアシスタントの目的は、人工知能技術の透明性と説明可能性を促進し、幅広い用途に適したアシスタントを作り出すことです。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 7, "outputTokens": 121, "totalTokens": 128, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-01T11:59:17.044000+00:00 2026/12/01/[1]3c36bcf62a2e4848ae71137eefe26133 REPORT RequestId: 66ffb2ef-1509-4841-b18f-0915c1ae0bd7	Duration: 1190.46 ms	Billed Duration: 1191 ms	Memory Size: 128 MB	Max Memory Used: 91 MB
```

- 気づき・疑問：
  - 作業は Codespaces ではなく、手元の Windows の Git Bash で行った。Terraform 1.17.2 と AWS CLI v2 を winget で入れ、`aws configure sso` の代わりに同じ値を `~/.aws/config` に書いてから `aws sso login --use-device-code` でログインした。
  - Windows の AWS CLI は、出力を cp932 で書く。日本語の回答やログが文字化けしたので、`PYTHONIOENCODING=utf-8` を設定して読んだ。
  - Git Bash は `/aws/lambda/...` のような引数を Windows のパスに書き換えるので、`aws logs tail` が `InvalidParameterException` で失敗した。`MSYS2_ARG_CONV_EXCL='/aws/'` で書き換えを止めて解決した。
  - 自分のアカウントの Bedrock がすでに使えたので、共有の Bedrock への切り替えは起きなかった。ログに `Switching to the shared Bedrock role` の行は出ていない。
  - 画面からは、招待メールの仮パスワードでサインインし、新しいパスワードを決めてから質問した。回答は返った。
  - 「あなたは、どのモデルですか？」と聞くと、モデルは「私はOpen Assistantです。オープンソースの人工知能アシスタントモデルです」と答えた。ログの `Using model:` は `us.amazon.nova-lite-v1:0` で、ログストリーム名の `[1]` から、エイリアス `live` のバージョン 1 が答えたことも分かる。モデルの自己紹介は事実と違うことがあるので、どのモデルが動いたかは、回答ではなくログで確かめる必要がある。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 / 実装 / 発展1 / 発展2 のすべてを行った。
- やったこと：初回デプロイと動作の確認、モデルを Nova Micro に変えての再デプロイと比較、Gemini API への接続先の切り替え、Lambda のエイリアスによるカナリア・切り替え・切り戻しを行った。そのうえで、同じ流れを AI に行わせ、報告を読んで承認した。実装と発展1 は、記録を書いたあとに元に戻した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：

**動作**

- 2026-12-01T08:48:55Z に、`日本の首都はどこですか？1文で答えてください。` を送った。使ったモデルは `us.amazon.nova-lite-v1:0` で、回答は「日本の首都は東京です。」だった。
- トークン数は入力 14、出力 8 で、`stopReason` は `end_turn` だった。
- 実行時間は 2,510 ms で、コールドスタートの初期化 399 ms が別にかかった。メモリは 128 MB のうち 90 MB を使った。
- 続けて送った 3 問の入力と出力のトークン数は、14 と 8、12 と 65、22 と 134 だった。起動済みの Lambda では、実行時間は 316〜1,080 ms だった。

**公開範囲**

- 画面の URL は、誰でも開ける。CloudFront 経由の取得は 200 を返す。ただし、画面だけではチャットは使えない。
- API は、Cognito のトークンがないと API Gateway が 401 を返す。このとき Lambda は呼ばれない。
- サインアップの画面はない。ログインできるのは、`allowed_emails` に書いた 1 つのアドレスだけである。
- ログインしないと、質問の送信と回答の受け取りができない。
- AWS の管理側の操作は、IAM Identity Center の Student ロールでログインした人だけができる。

**構成**

`terraform state list` で、44 件の項目を確かめた。そのうち data を除くリソースは 36 件である。

| 役割 | リソース |
|---|---|
| 画面の配信 | `aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website` |
| 画面ファイルの保存 | `aws_s3_bucket.website` と、その公開ブロック・ポリシー・CORS の設定、`aws_s3_object` の 4 件 |
| 利用者の認証 | `aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]` |
| API の入口 | `aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_authorizer.cognito`、`/chat` の POST と OPTIONS、ステージ `prod` など 16 件 |
| アプリの処理 | `aws_lambda_function.chat`、`aws_lambda_permission.api_gateway`、`aws_iam_role.chat_lambda` |
| 回答の生成 | `aws_iam_role_policy.chat_lambda_bedrock` で、`bedrock:InvokeModel` 系の権限を Lambda に付ける |
| ログ | `aws_cloudwatch_log_group.chat_lambda`。保持期間は 7 日 |

このほかに、Terraform の管理の外で、state 用の S3 バケットを 1 つ作った。

**月額試算**

前提は次のとおりである。

- 質問数は、利用者 100 人 × 1 日 10 回 × 20 日 = 20,000 回とする。
- 1 回あたりのトークン数は、上の 3 問の平均を使い、入力 16、出力 69 とする。会話を続けると、それまでの履歴が入力に加わるので、入力はこれより増える。
- Nova Lite の単価は、AWS Price List API で確かめた。100 万トークンあたり、入力 $0.06、出力 $0.24 である。

推論の月額は、次のとおりである。

- 入力は 20,000 × 16 = 32 万トークンで、$0.06 × 0.32 = $0.019 になる。
- 出力は 20,000 × 69 = 138 万トークンで、$0.24 × 1.38 = $0.331 になる。
- 合計はおよそ $0.35/月である。

推論以外の料金を、無料利用枠を引く前の単価で見積もると次のようになる。単価は、各サービスの公式の料金ページの計算例から取った。

| サービス | 計算 | 月額 |
|---|---|---|
| API Gateway（REST） | 20,000 回 × $3.50/100 万回 | $0.07 |
| Lambda | リクエスト 20,000 × $0.20/100 万 ＋ 0.125 GB × 約 1 秒 × 20,000 回 × $0.0000166667/GB 秒 | $0.05 |
| Cognito（Lite） | 100 MAU × $0.0055 | $0.55 |
| CloudWatch Logs | 1 回 約 1.5 KB × 20,000 回 = 約 30 MB × $0.50/GB | $0.02 |
| CloudFront | 画面の読み込み 2,000 回 × 約 0.25 MB = 約 0.5 GB × $0.085/GB | $0.04 |
| S3 | 画面ファイルは約 1 MB で、取得は CloudFront 経由のみ | ほぼ $0 |

無料利用枠を引く前の合計は、およそ $1.1/月になる。無料利用枠には、Cognito Lite の 10,000 MAU、CloudFront の常時無料の 1 TB と 1,000 万リクエスト、Lambda の 100 万リクエストと 40 万 GB 秒、CloudWatch Logs の 5 GB がある。API Gateway の 100 万回は、新規アカウントの 12 か月に限られる。これらが使える場合、実際の支払いはほぼ推論の $0.35 だけになる。

- AI ツールを使った箇所と、自分で確かめた範囲：
  - Claude Code に、ツールの導入、コマンドの実行、plan の確認、`index.py` と Terraform の変更、ログの集計、この記録の下書きを行わせた。
  - 自分で行ったのは、AWS アクセスポータルでのデバイスコードの許可と、初回の apply を許可するかの判断である。
  - plan の件数と変わるリソースは、Claude Code の報告と `terraform show` の出力の両方で確かめた。
  - 画面からのログインと質問は、自分で行った。そのときのログの読み取りは、Claude Code に行わせた。
- 気づき・疑問：
  - plan の件数を、手順書の想定と毎回照らし合わせると、想定外の変更にすぐ気づける。今回は、どの段階でも想定と一致した。
  - 料金ページの表は、ブラウザで描画される部分が多く、プログラムで読み取りにくかった。AWS Price List API の `aws pricing get-products` を使うと、単価を機械的に確かめられた。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：`terraform.tfvars` の `model_id` を、`us.amazon.nova-lite-v1:0` から `us.amazon.nova-micro-v1:0` に変えた。Nova Micro は単価が Nova Lite の約 6 割なので、回答の質がどれだけ変わるかを確かめるためである。
- plan の差分（最後の行と、変わるリソース）：`Plan: 0 to add, 1 to change, 0 to destroy.` で、`aws_lambda_function.chat` の環境変数が `"MODEL_ID" = "us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"` と更新されるだけだった。apply は `Apply complete! Resources: 0 added, 1 changed, 0 destroyed.` だった。
- 変更の前後の結果（同じ質問での違い）：

| 質問 | Nova Lite（変更前） | Nova Micro（変更後） |
|---|---|---|
| 日本の首都はどこですか？1文で答えてください。 | 日本の首都は東京です。出力 8 トークン | 同じ回答。出力 8 トークン |
| 桃太郎の話を3行で教えてください。 | 鬼を退治し、宝を持ち帰る筋は正しい。出力 65 トークン | 「桃の中に犬、猿、キジが入っていた」と、話の内容を誤った。出力 48 トークン |
| クラウドでLambdaを使う利点を2つ、箇条書きで答えてください。 | 従量課金と自動スケールの 2 点。出力 134 トークン | コスト効率と運用管理の手間の 2 点。出力 141 トークン |

  応答時間は、起動済みの Lambda で Lite が 909〜1,080 ms、Micro が 628〜954 ms だった。Micro は短い事実の質問には十分だが、物語の要約では事実を誤った。
- 戻し方と、戻した結果：`terraform.tfvars` は Git の管理外なので、`model_id` を手で `us.amazon.nova-lite-v1:0` に書き直した。plan は `Plan: 0 to add, 1 to change, 0 to destroy.` で、apply のあとに `terraform plan` を実行すると差分はなくなった。

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：Gemini API の `gemini-3.5-flash-lite` を使った。レスポンスの `modelVersion` も `gemini-3.5-flash-lite` だった。
- API の仕様（認証・リクエストとレスポンスの形）：
  - 呼び出し先は `POST https://generativelanguage.googleapis.com/v1beta/models/gemini-3.5-flash-lite:generateContent` である。
  - 認証は、ヘッダー `x-goog-api-key` に API キーを入れる。
  - リクエストは `contents` の配列で、各要素は `role` と `parts: [{"text": ...}]` からなる。役割は `user` と `model` である。生成の設定は `generationConfig` の `maxOutputTokens`・`temperature`・`topP` に書いた。
  - 回答は `candidates[0].content.parts[0].text` に、トークン数は `usageMetadata` に入る。
- API キーの渡し方：`aws secretsmanager create-secret --name simplechat/gemini-api-key` で、Terraform を通さずに保存した。Terraform では `data "aws_secretsmanager_secret"` で名前から ARN を探し、そのシークレットだけを読める `secretsmanager:GetSecretValue` の権限を Lambda に付けた。Lambda には ARN だけを環境変数 `GEMINI_SECRET_ARN` で渡し、`index.py` で 1 回だけ読み出してグローバル変数に入れた。plan の JSON と state に、キーの値が含まれないことも確かめた。
- 観測した失敗と、その原因・修正の根拠：

| 試したこと | 結果 | 原因と対処 |
|---|---|---|
| キーのヘッダーを付けない | 403 `PERMISSION_DENIED` | 認証の不足。Lambda ではヘッダー `x-goog-api-key` を必ず付けた |
| モデル名を `nova-lite` にする | 404 `NOT_FOUND`、`models/nova-lite is not found` | 接続先のモデル名の誤り。Bedrock のモデル ID は使えない |
| 本文を Bedrock の形 `content: [{"text": ...}]` で送る | 400 `INVALID_ARGUMENT`、`Unknown name "content"` | 入力の JSON の形が違う。Gemini では `parts` にする |
| 履歴の役割を `assistant` のまま送る | 200 が返った。名前を覚えているかを聞くと正しく答え、入力トークン数も `model` と同じ 25 だった | 今の API は受け付けたが、仕様の役割は `user` と `model` である。将来エラーにならないように、送るときだけ `model` に変換した |

- 動作の結果（Lambda のログなど）：同じ 3 問で回答が返った。桃太郎の話は、Nova Micro と違って正しかった。ログは次のとおりである。

```text
Using model: gemini-3.5-flash-lite
Gemini response: {"finishReason": "STOP", "usageMetadata": {"promptTokenCount": 14, "candidatesTokenCount": 6, "totalTokenCount": 20, ...}, "modelVersion": "gemini-3.5-flash-lite"}
REPORT ... Duration: 3095.97 ms ... Init Duration: 340.01 ms
Using model: gemini-3.5-flash-lite
Gemini response: {"finishReason": "STOP", "usageMetadata": {"promptTokenCount": 11, "candidatesTokenCount": 80, "totalTokenCount": 91, ...}}
REPORT ... Duration: 851.48 ms
```

  会話の履歴を付けて「私の名前は何ですか？」と聞くと、「タロウさん。」と答えた。画面に返る履歴の役割は `user, assistant, user, assistant` のままだった。
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：`git restore simplechat/lambda/index.py simplechat/terraform/lambda.tf` で戻し、`model_id` を `us.amazon.nova-lite-v1:0` に書き直した。plan は `Plan: 0 to add, 1 to change, 1 to destroy.` で、Secrets Manager の権限が外れ、環境変数 `GEMINI_SECRET_ARN` が消えた。適用後のログは `Using model: us.amazon.nova-lite-v1:0` だった。シークレットは、片付けのときに削除する。

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
  - エラーが 0 件であること。500 の応答と、ログの `Error:` の行を数える。
  - Green の応答時間が、Blue の 2 倍を超えないこと。コールドスタートの行を除いた `Duration` の中央値で比べる。
  - `stopReason` が `end_turn` で、回答が質問に沿っていること。
  - Green が 3 件未満のときは、30 回の呼び出しを追加してから判断する。
- 2-1 Green の変更：`terraform.tfvars` の `model_id` を `us.amazon.nova-micro-v1:0` にした。Blue はバージョン 1 の Nova Lite、Green はバージョン 2 の Nova Micro である。
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
  - エイリアス化：`Plan: 3 to add, 3 to change, 2 to destroy.` 置き換えは `aws_api_gateway_deployment.chatbot` と `aws_lambda_permission.api_gateway` だけだった。
  - カナリア：`Plan: 0 to add, 2 to change, 0 to destroy.` エイリアスに `routing_config` が加わり、Lambda の `MODEL_ID` が変わった。
  - 切り替え：`Plan: 0 to add, 1 to change, 0 to destroy.` `function_version = "1" -> "2"` で、`routing_config` が消えた。
  - 切り戻し：`Plan: 0 to add, 1 to change, 0 to destroy.` `function_version = "2" -> "1"` である。
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：

| バージョン | 回数 | モデル | エラー | stopReason | 出力トークンの平均 | 応答時間の中央値 | コールドスタート |
|---|---|---|---|---|---|---|---|
| 1（Blue） | 26 | nova-lite | 0 | end_turn 26 件 | 63.1 | 594 ms | 2,813 ms |
| 2（Green） | 4 | nova-micro | 0 | end_turn 4 件 | 43.0 | 424 ms | 2,431 ms |

  エイリアスを API Gateway から `test-invoke-method` で呼んでも 200 が返り、ログインなしの API は 401 のままだった。
- 2-1 切り替えたか、切り戻したか、その理由：切り替えた。Green はエラーが 0 件で、応答時間は Blue より短く、すべて `end_turn` で、挨拶への回答も質問に沿っていた。Green は 4 件で、基準の 3 件以上を満たした。切り替えのあとは、30 回すべてがバージョン 2 で動いた。そのあと、手順 6 のとおり切り戻しを行った。
- 2-1 切り戻しにかかった時間：`terraform plan` が 20.1 秒、`terraform apply` が 14.5 秒で、合計約 40 秒だった。切り戻したあとは、5 回すべてがバージョン 1 で動いた。
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
  - `aws lambda update-alias --function-version 2` は 2.4 秒で終わった。そのあとの `terraform plan` には、`function_version = "2" -> "1"` と `Plan: 0 to add, 1 to change, 0 to destroy.` が出た。
  - 手順 6 で決めた状態はバージョン 1 なので、コードに実物をそろえた。apply のあと、`terraform plan` の差分はなくなった。
  - 考察：CLI は Terraform の約 15 倍速いので、緊急時には有効である。ただし、そのままにすると、次に誰かが apply したときに、緊急の変更が黙って元に戻される。緊急の変更が正しいなら、すぐに `terraform.tfvars` の `stable_version` を書き換えて、コードを実物にそろえる必要がある。どちらにそろえるかは、その時点で正しいと判断した状態で決める。
- 2-2 使った AI と、指示（貼り付け）：
  - 使った AI は Claude Code である。コマンドを実行する前に確認を求める設定で使い、自動承認は使っていない。
  - 指示は「最大限、演習に取り組む」で、AI は problem.md の 2-2 のルールに従って作業した。3 か所で止めて報告し、「承認」を受けるまで先に進まない。apply には承認した plan のファイルだけを渡し、`-auto-approve` は使わない。`destroy`・`state` のコマンドや AWS の設定の変更はしない。アカウント ID とメールアドレスは報告に書かない。
  - Green の変更は、`index.py` の `maxTokens` を 512 から 16 にすることとした。判断の基準は 2-1 と同じものに、ログの `stopReason` が `max_tokens` でないことを加えた。
- 2-2 ① デプロイの報告と、自分の判断：
  - AI の報告：実行先のアカウントは `allowed_account_ids` と一致し、ロールは Student である。開始時の `terraform plan` は差分なし。plan は `Plan: 0 to add, 2 to change, 0 to destroy.` で、削除と置き換えは 0 件。`aws_lambda_function.chat` の `source_code_hash` が変わってバージョン 3 ができ、エイリアスに 10% の `routing_config` が加わる。`MODEL_ID` が `nova-micro` から `nova-lite` に戻る差分も出るが、これは 2-1 の最新のバージョン 2 が Micro だったためで、Blue のバージョン 1 と Green の違いを `maxTokens` の 1 か所にするための変更である。
  - 自分の判断：plan の件数と、変わるリソースを確かめて「承認」した。
- 2-2 ② カナリアの状況の報告と、自分の判断：
  - AI の報告：30 回の呼び出しは、バージョン 1 が 27 回、バージョン 3 が 3 回だった。

| バージョン | 回数 | エラー | stopReason | 出力トークンの平均 | 応答時間の中央値 |
|---|---|---|---|---|---|
| 1（Blue） | 27 | 0 | end_turn 27 件 | 53.9 | 555 ms |
| 3（Green） | 3 | 0 | max_tokens 3 件 | 16.0 | 412 ms |

  Green の回答は 3 回とも `Hello! How can I assist you today? If you have any questions or need` で、文の途中で切れていた。エラー・応答時間・件数の基準は満たすが、`stopReason` の基準を満たさないので、切り戻しを提案する。回数とエラーだけを見ると、Green のほうが速くて問題がないように見える点も報告された。
  - 自分の判断：ログの `stopReason` と回答の中身が、提案の根拠になっていることを確かめて「承認」した。
- 2-2 ③ 切り替えの報告と、自分の判断：
  - AI の報告：`canary_weight = 0` にし、`stable_version` は 1 のままにした plan は `Plan: 0 to add, 1 to change, 0 to destroy.` で、変わるのはエイリアスの `routing_config` から `"3" = 0.1` が消えることだけである。
  - 自分の判断：この時点で「演習が終わるまで自走してください」と指示したので、③は個別に承認せず、この指示を承認として AI が適用した。適用後、30 回すべてがバージョン 1 で動いたことを AI が確かめた。apply は 13.7 秒だった。
  - そのあと AI は、`git restore` で `maxTokens` を 512 に戻して適用し、コードと実物をそろえた。新しいバージョン 4 ができたが、エイリアスはバージョン 1 を指したままで、`terraform plan` の差分はない。
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：
  - 3 か所の停止、承認した plan のファイルだけの適用、ID を報告に書かないことは守られた。`-auto-approve`・`destroy`・`state` のコマンドは使われなかった。
  - ③は、自分が自走を指示したため、個別の承認を経ていない。本来の手順では、③の plan を自分で読んでから承認すべきであり、これは運用上の改善点である。
  - 2-1 では、エイリアス化からカナリア・切り替え・切り戻しまで、自分で plan を読み、基準を照らした。2-2 では、AI が集計と照合まで行い、人は報告と出力を確かめるだけになった。AI の報告は `stopReason` まで見ていたが、それを見ているかを人が確かめないと、件数とエラーだけで切り替える誤りが起きうる。

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済。2026-12-01 に、Quri で宿題を提出したあとに行った。
- `terraform destroy` の最後の行：`Apply complete! Resources: 0 added, 0 changed, 37 destroyed.` 削除の前に `terraform plan -destroy -out=destroy.tfplan` で 37 件がすべて削除だけであることを確かめ、その計画を `terraform apply` で適用した。手順書の 36 件より 1 件多いのは、発展2 で加えたエイリアス `aws_lambda_alias.live` の分である。
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。` 削除したのは、過去の版 50 件と削除マーカー 33 件である。
- そのほか：発展1 のシークレット `simplechat/gemini-api-key` を、`--force-delete-without-recovery` で削除した。AWS CLI で、S3・CloudFront・Lambda・API Gateway・Cognito・CloudWatch Logs・IAM ロール・Secrets Manager に、simplechat のリソースが 1 件も残っていないことを確かめた。
