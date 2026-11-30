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
- STEP 4 の `cloudfront_distribution_id`：`E36EJOYXBLP6EB`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/1.1 401 Unauthorized`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-11-30T13:13:30.588000+00:00 2026/11/30/[$LATEST]77e49b34de5a49b6a8bd8dd01736c8fa Using model: us.amazon.nova-lite-v1:0
2026-11-30T13:13:32.920000+00:00 2026/11/30/[$LATEST]77e49b34de5a49b6a8bd8dd01736c8fa Bedrock response: {"output": {"message": {"content": [{"text": "クラウドとオンプレミスは、IT資産の管理方法やコスト構造、拡張性において大きく異なります。まず、管理の責任に関しては、クラウドではプロバイダーがハードウェアやインフラの管理を行い、ユーザーはアプリケーションとデータに集中できます。一方、オンプレミスでは、企業自身がハードウェアからソフトウェアまで全ての管理を行います。\n\n費用面では、クラウドは従量課金制であり、使用した分だけ支払うため、初期投資が抑えられますが、長期的な利用ではコストが積み上がる可能性があります。一方、オンプレミスでは高額な初期投資が必要ですが、長期的な利用コストは安定しています。\n\nスケーリングに関しては、クラウドは柔軟性が高く、需要に応じて瞬時にリソースを増減できます。オンプレミスは、物理的な制約があるため、スケーリングには時間がかかります。これらの違いにより、企業は事業ニーズに合わせて適切な選択をする必要があります。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 35, "outputTokens": 231, "totalTokens": 266, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-11-30T13:13:32.929000+00:00 2026/11/30/[$LATEST]77e49b34de5a49b6a8bd8dd01736c8fa REPORT RequestId: 3806f023-c5da-4e3e-9d42-fd32038a3482	Duration: 4154.24 ms	Billed Duration: 4519 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 363.89 ms
```

- 気づき・疑問：AWS を操作するための IAM Identity Center（SSO）のログインと、作ったアプリに入る Cognito のログインは別物だった。SSO は、講座に登録したメールアドレスで初回ログイン（検証コード → パスワード設定）をしないと使えず、別のアドレスでは「アクセスが拒否されました」になった。アプリのログインでは、ブラウザの自動入力で別のアドレスが入り `Incorrect username or password.` になったが、`allowed_emails` に書いたとおりのアドレスを打ち直すとログインできた。ログに `Switching to the shared Bedrock role` は出ず、自分のアカウントの Bedrock で回答していた。Windows の AWS CLI では、日本語を含むログを表示すると `'charmap' codec` のエラーになり、`PYTHONIOENCODING=utf-8` を設定して表示した。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：実装（基礎・実装を完了。発展1・発展2 は未着手）
- やったこと：SSO でログインして実行先（アカウント・ロール・リージョン）を確かめ、state 用バケットを作り、plan を読んでから apply した。公開 URL でログインして質問し、ログイン前の API が 401 になること、Lambda のログを確かめた。月額試算は、ログの `usage` と AWS Pricing API の単価で計算した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：

#### 動作

| 項目 | ログで確かめた値 |
|---|---|
| 時刻 | 2026-11-30 13:13:30（UTC）＝ 22:13:30（JST） |
| 質問 | 「クラウドとオンプレミスの違いを、管理の責任・費用・スケーリングの3点から200字程度で説明してください。」（新しい会話の 1 問目） |
| 使ったモデル | `us.amazon.nova-lite-v1:0`（自分のアカウントの Bedrock。共有ロールへの切り替えなし） |
| トークン数 | 入力 35、出力 231、合計 266（`stopReason: end_turn`。上限 512 に達せず最後まで生成） |
| 実行時間 | Duration 4,154 ms（課金 4,519 ms）、Init Duration 364 ms（コールドスタート）、メモリ使用 90 MB / 128 MB |

回答は 3 点（管理の責任・費用・スケーリング）に沿っていたが、「200字程度」の指定に対して、実際はその数倍の長さだった。

#### 公開範囲

| 対象 | 誰が使えるか | 確かめ方 |
|---|---|---|
| 画面の URL（CloudFront） | URL を知っている人なら誰でも、画面（ログインフォーム）を開ける | URL に HTTP 200 が返ることを確認 |
| 画面ファイルの S3 バケット | 直接は誰も読めない。CloudFront（OAC）からの読み取りだけを許可 | Terraform の定義（Public Access Block とバケットポリシー） |
| API（`POST /chat`） | Cognito のトークンを持つ、ログインした利用者だけ | トークンなしの `curl` で `401 Unauthorized` |
| サインアップ | できない。`allowed_emails` に書いたアドレス 1 件だけを Terraform が作成 | 画面に Create Account のタブがない |

ログインしないと、質問を送って回答を得ることができない（Bedrock も Lambda も呼ばれない。401 は API Gateway が返すので、Lambda のログにも出ない）。画面の HTML・JavaScript 自体は誰でも取得できるので、画面のコードに秘密の情報を入れてはいけない。

#### 構成（`terraform state list` で確認）

| 役割 | AWS のサービス | リソース |
|---|---|---|
| 画面の配信（CDN） | CloudFront | `aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website` |
| 画面ファイルの保存 | S3 | `aws_s3_bucket.website`、`aws_s3_bucket_policy.website`、`aws_s3_bucket_public_access_block.website`、`aws_s3_bucket_cors_configuration.website`、`aws_s3_object.index_html`・`config_js`・`frontend`（JS と CSS の 2 件） |
| 利用者の認証 | Cognito | `aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]` |
| API の入口 | API Gateway | `aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_authorizer.cognito`、`aws_api_gateway_resource.chat`、`aws_api_gateway_method.chat_post`・`options`、`aws_api_gateway_integration.*`、`aws_api_gateway_deployment.chatbot`、`aws_api_gateway_stage.prod` ほか |
| アプリの処理 | Lambda | `aws_lambda_function.chat`、`aws_lambda_permission.api_gateway`、`aws_iam_role.chat_lambda`、`aws_iam_role_policy_attachment.chat_lambda_basic` |
| 回答の生成 | Bedrock | Bedrock 自体はリソースを作らない。`aws_iam_role_policy.chat_lambda_bedrock`（呼び出しの権限）と、Lambda の環境変数 `MODEL_ID` |
| ログ | CloudWatch Logs | `aws_cloudwatch_log_group.chat_lambda` |

このほか、Terraform の state は、スクリプトで作った別の S3 バケット（`simplechat-tfstate-<ACCOUNT_ID>-us-east-1`）にある。

#### 月額試算（推論）

前提：

- 質問数：利用者 100 人 × 1 日 10 回 × 20 日 = 月 20,000 回
- 1 回のトークン数：上のログの実測値（入力 35、出力 231）。新しい会話の 1 問目の値
- 単価：Nova Lite、us-east-1、オンデマンド。AWS Pricing API（`aws pricing get-products`、2026-11-30 取得）で、入力 0.00006 USD / 1K トークン（＝ 0.06 USD / 100 万）、出力 0.00024 USD / 1K トークン（＝ 0.24 USD / 100 万）

```text
1 回あたり: 35 × 0.06/1,000,000 + 231 × 0.24/1,000,000
          = 0.0000021 + 0.00005544 = 0.00005754 USD
月額:       20,000 × 0.00005754 ≒ 1.15 USD/月（無料利用枠を引く前）
```

- 費用のほとんどは出力（約 96%）。回答を短くすると、費用も応答時間も下がる
- 会話を続けると、それまでの会話も入力に入るので、入力トークンは 1 問ごとに増える。たとえば 5 往復の会話の平均で入力が 500 トークンになると、入力の費用は約 14 倍（0.04 → 0.60 USD/月）になる
- これは推論だけの金額。Lambda（20,000 回 × 約 4 秒 × 128 MB）、API Gateway（REST API のリクエスト料金）、CloudFront・S3（画面の配信）、CloudWatch Logs（ログの保存）、Cognito（利用者数）にも利用量に応じた料金がかかる。無料利用枠の条件は別に確かめる必要がある

- AI ツールを使った箇所と、自分で確かめた範囲：Claude Code（デプロイ担当）が、state 用バケットの作成、plan の作成と要約、apply（本人が plan の報告を読んで承認した後）、`curl`・ログ・`terraform state list`・単価の取得、実装の変更と戻し、片付け（いずれも本人が plan の報告を読んで承認した後）と、この記録を行った。Codex は、教材とコードの調査、画面のビルド、記録の下書きと実装の準備案を作った。本人は、SSO のログイン、plan の報告を読んだうえでの apply の承認、画面でのログインと質問、回答の確認を行った。
- 気づき・疑問：画面を配信すること（誰でも）と、API を使えること（ログインした人だけ）は、別の仕組みで制御されている。回答は「200字程度」より長く、出力トークンが費用の大半を占めていたので、実装では `maxTokens` を下げたときの変化を確かめる。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：`simplechat/lambda/index.py` の `inferenceConfig.maxTokens` を `512` から `128` に変えた（1 行だけ）。基礎で、「200字程度」と頼んでも回答はその数倍の長さで、出力トークンが推論の費用の約 96% を占めていたため、出力の上限を下げると費用・応答時間・回答がどう変わるかを確かめた。第7回スライド104で、指定モデル以外は使わないよう注意があったので、モデル（`us.amazon.nova-lite-v1:0`）と `temperature`（0.7）は変えていない。

```diff
-                "maxTokens": 512,
+                "maxTokens": 128,
```

- plan の差分（最後の行と、変わるリソース）：`Plan: 0 to add, 1 to change, 0 to destroy.` 変わるのは `aws_lambda_function.chat` だけで、update in-place（`source_code_hash` と `last_modified`）。モデル ID・環境変数・権限・ほかのリソースは変わらず、削除や置き換えはない。apply の最後の行は `Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`

```text
  # aws_lambda_function.chat will be updated in-place
  ~ resource "aws_lambda_function" "chat" {
        id                             = "simplechat-chat"
      ~ last_modified                  = "2026-11-30T13:06:45.818+0000" -> (known after apply)
      ~ source_code_hash               = "wLaoooYIl62rRhr3LpcUN2ME5TSAPDCbkJJ6kz9TmP8=" -> "tWxPOjeZ7xvzMJdmdVb00snKdTKo6Wis+UHoT+TY4RU="
        tags                           = {}
        # (30 unchanged attributes hidden)

        # (4 unchanged blocks hidden)
    }

Plan: 0 to add, 1 to change, 0 to destroy.
```

- 変更の前後の結果（同じ質問での違い）：どちらも「会話をクリア」したあとの 1 問目で、同じ質問（「クラウドとオンプレミスの違いを、管理の責任・費用・スケーリングの3点から200字程度で説明してください。」）を送った。

| 項目 | 変更前（maxTokens 512） | 変更後（maxTokens 128） |
|---|---|---|
| ログの payload の `maxTokens` | 512 | 128 |
| モデル | `us.amazon.nova-lite-v1:0` | `us.amazon.nova-lite-v1:0`（同じ） |
| 入力トークン | 35 | 35 |
| 出力トークン | 231 | 128（上限ちょうど） |
| `stopReason` | `end_turn`（最後まで生成） | `max_tokens`（上限で打ち切り） |
| Duration | 4,154 ms | 3,327 ms（約 20% 短い） |
| 1 回の推論の費用 | 0.0000575 USD | 0.0000328 USD（月 20,000 回で 1.15 → 0.66 USD） |
| 回答 | 3 点すべてに答え、最後にまとめもある | 「管理の責任」を説明し、「費用」の途中（「…支払うため、初期」）で切れた。「スケーリング」には触れていない |

どちらもコールドスタート（Init Duration 約 350 ms）を含む 1 回ずつの値なので、時間の差は目安。変更後のログ（STEP 5 の手順 7 のコマンドに `?"Calling Bedrock"` を加えたもの。payload の行は長いので、`maxTokens` の部分だけ確かめた）：

```text
2026-11-30T13:20:14.064000+00:00 2026/11/30/[$LATEST]2e3d484cfb0747c88c1e346552d8ebbd Using model: us.amazon.nova-lite-v1:0
2026-11-30T13:20:14.064000+00:00 2026/11/30/[$LATEST]2e3d484cfb0747c88c1e346552d8ebbd Calling Bedrock invoke_model API with payload: {"messages": [{"role": "user", "content": [{"text": "クラウドとオンプレミスの違い …（以下省略）
2026-11-30T13:20:15.662000+00:00 2026/11/30/[$LATEST]2e3d484cfb0747c88c1e346552d8ebbd Bedrock response: {"output": {"message": {"content": [{"text": "クラウドとオンプレミスの違いを管理の責任、費用、スケーリングの観点から説明します。まず、管理の責任で …（以下省略）
2026-11-30T13:20:15.665000+00:00 2026/11/30/[$LATEST]2e3d484cfb0747c88c1e346552d8ebbd REPORT RequestId: f58e65ff-aa04-40d2-81f8-21a4ab77c7fc	Duration: 3327.10 ms	Billed Duration: 3674 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 346.11 ms
```

考察：`maxTokens` は「短く答えさせる」設定ではなく、「上限で生成を打ち切る」設定だった。モデルは短くまとめようとせず、同じ調子で書き始めて途中で切られたので、費用と時間は減ったが、回答として使えないものになった。しかも画面には途中で切れたことが表示されないので、利用者は気づきにくい。回答を短くしたいときは、プロンプト（システムプロンプト）で長さを指示し、`maxTokens` は暴走を防ぐ安全の上限として、ふつうの回答より十分大きく取るのがよい。`stopReason` が `max_tokens` になった回数をログで数えれば、上限が小さすぎないかを監視できる。

- 戻し方と、戻した結果：リポジトリ直下で `git restore simplechat/lambda/index.py` を実行し、`git diff` に `index.py` が出ないことを確かめた。`terraform plan -out=day7.tfplan` は `Plan: 0 to add, 1 to change, 0 to destroy.`（`aws_lambda_function.chat` の update in-place だけ）で、`source_code_hash` が `tWxPOj…` → `wLaooo…`（初回デプロイと同じ値）に戻ることを確かめてから apply した（`Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`）。apply のあとの `terraform plan` は `No changes.` だった。同じ質問を新しい会話で送ると、ログの payload は `maxTokens: 512`、`Using model: us.amazon.nova-lite-v1:0`、入力 35・出力 243 トークン、`stopReason: end_turn`、Duration 4,164 ms で、回答は 3 点すべてに答えて最後まで表示された（出力が 231 → 243 と少し違うのは、`temperature` 0.7 で毎回の生成が変わるため）。元の状態に戻ったと判断した。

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

- 片付けの状況：済（2026-11-30）。`terraform plan -destroy` で削除対象が 36 件（apply で作ったものだけ）であることを確かめてから削除した。削除後に AWS CLI で、名前が `simplechat` で始まる S3 バケット・CloudFront のディストリビューション・Lambda・API Gateway・Cognito のユーザープール・CloudWatch のロググループ・IAM ロールが残っていないことを確かめた。
- `terraform destroy` の最後の行：`Apply complete! Resources: 0 added, 0 changed, 36 destroyed.`（`terraform plan -destroy -out=destroy.tfplan` で保存した削除計画を、内容を確かめてから `terraform apply destroy.tfplan` で適用したため、`Destroy complete!` ではなくこの表示になった）
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。`（版 15 件・削除マーカー 9 件も削除）
