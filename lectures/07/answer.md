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
      + source_code_hash               = "brxEawySDbKyPxuBaYHMWxOTTst568fAsfmeVyulcu0="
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
- STEP 4 の `cloudfront_distribution_id`：E1URKLFY869OKO
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-06T15:40:02.658000+00:00 2026/12/06/[$LATEST]7851c0e42e1d41f194f4d60b33d8438a Using model: us.amazon.nova-lite-v1:0
2026-12-06T15:40:04.944000+00:00 2026/12/06/[$LATEST]7851c0e42e1d41f194f4d60b33d8438a Bedrock response: {"output": {"message": {"content": [{"text": "「何ができる？」という問いに対する回答は、その質問の文脈や個人のスキル、資源に大きく依存します。以下はいくつかの例です：\n\n### 個人の能力に基づくことができること\n1. **学問的能力**:\n   - 数学の問題を解く\n   - 文学作品の分析\n   - 科学実験の設計と実施\n\n2. **創造的能力**:\n   - 絵を描く\n   - 音楽を作曲する\n   - 小説を書く\n\n3. **運動能力**:\n   - スポーツの練習（例：サッカー、バスケットボール）\n   - ヨガやピラティス\n   - ダンス\n\n4. **技術的能力**:\n   - プログラミング（Web開発、アプリ開発）\n   - 機械の修理\n   - 料理\n\n5. **社会的能力**:\n   - コミュニケーションスキルの向上\n   - チームで協力してプロジェクトを完了する\n   - 紛争解決\n\n### 資源や環境に基づくことができること\n1. **職業**:\n   - エンジニアとしてプロジェクトに取り組む\n   - 教師として授業を行う\n   - 医療従事者として患者のケアを行う\n\n2. **組織やチーム**:\n   - チームで新製品を開発する\n   - コミュニティイベントを企画する\n   - 慈善活動に参加する\n\n3. **経済的資源**:\n   - 投資を行い資産を増やす\n   - 起業してビジネスを立ち上げる\n   - 不動産を購入する\n\n### デジタルプラットフォームに基づくことができること\n1. **ソーシャルメディア**:\n   - ブランドを宣伝する\n   - オンラインコミュニティに参加する\n   - コンテンツを作成・共有\n\n2. **オンライン教育**:\n   - オンラインコースを開発・提供する\n   - ウェビナーやオンラインセミナーを開催する\n   - オンライン学習コミュニティを構築する\n\n### 趣味や興味に基づくことができること\n1. **趣味**:\n   - ガーデニング\n   - 写真撮影\n   - 釣り\n\n2. **興味**:\n   - 旅行計画と"}], "role": "assistant"}}, "stopReason": "max_tokens", "usage": {"inputTokens": 4, "outputTokens": 512, "totalTokens": 516, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T15:40:04.959000+00:00 2026/12/06/[$LATEST]7851c0e42e1d41f194f4d60b33d8438a REPORT RequestId: 5ba8968b-63d4-4e9a-9790-e3a2969989f2    Duration: 4298.38 ms    Billed Duration: 4661 ms        Memory Size: 128 MB     Max Memory Used: 90 MB Init Duration: 362.56 ms
```

- 気づき・疑問：lambda.tfなどで設計を作り、terraformでそのplanの作成とapplyを行うことでAWSを使ったデプロイができることがわかった。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：演習の STEP 1〜5 で simplechat を Terraform で自分の AWS アカウントにデプロイし、ログイン・質問・ログインなしでの API 呼び出し（401）・Lambda のログを確かめた。ログ・`terraform state list`・Terraform の設定をもとに、動作・公開範囲・構成・月額試算をまとめた。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作
    - 時刻：2026-12-06T15:40:02Z（日本時間 12/7 0:40）に、画面から短い質問を 1 回送った
    - モデル：`us.amazon.nova-lite-v1:0`。ログに `Switching to the shared Bedrock role` は出ておらず、自分のアカウントの Bedrock で回答した
    - トークン数：入力 4・出力 512（合計 516）。`stopReason` が `max_tokens` で、`index.py` の `maxTokens: 512` の上限で回答が途中で切れていた
    - 実行時間：Duration 4,298 ms（Billed 4,661 ms）。初回の呼び出しで Init Duration 363 ms があり、Billed はほぼ Duration＋Init。メモリは 128 MB 中 90 MB を使用
  - 公開範囲
    - 画面の URL（CloudFront）：URL を知っていれば誰でも開けるが、表示されるのはログイン画面。HTTP は HTTPS に転送される。S3 バケットは一般公開をブロックし、CloudFront（OAC）からの読み取りだけを許可しているので、S3 に直接はアクセスできない
    - API（API Gateway の `POST /chat`）：API Gateway が Cognito のトークンを確かめる。ログインせずに呼ぶと 401 になり、Lambda は呼ばれない（ログにも出ない）。Lambda を呼べるのは、この API の `POST /chat` だけ
    - サインアップ：できない（`allow_admin_create_user_only = true`）。ログインできるのは `allowed_emails` に書いた自分のアドレス 1 件だけ
    - ログインしないとできないこと：質問の送信（API・Lambda・Bedrock の利用）。画面が読み込む `config.js` の API の URL や Cognito の ID は誰でも見えるが、秘密の値ではなく、それだけでは API を使えない
  - 構成（`terraform state list` で 36 リソース。`data.*` は読み取りだけで、作成するリソースではない）
    - 画面の配信（CDN）：`aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website`
    - 画面ファイルの保存：`aws_s3_bucket.website`（＋`_public_access_block`・`_policy`・`_cors_configuration`）、`aws_s3_object.index_html`・`config_js`・`frontend["assets/..."]`（2 件）
    - 利用者の認証：`aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]`
    - API の入口：`aws_api_gateway_rest_api.chatbot`・`resource.chat`・`method.chat_post`・`authorizer.cognito`・`integration.chat_post`・`deployment.chatbot`・`stage.prod`（ほかに CORS の OPTIONS・エラー応答用が 10 件）
    - アプリの処理：`aws_lambda_function.chat`、`aws_lambda_permission.api_gateway`、`aws_iam_role.chat_lambda`、`aws_iam_role_policy_attachment.chat_lambda_basic`
    - 回答の生成：Bedrock 自体は Terraform のリソースではない。呼び出しの権限が `aws_iam_role_policy.chat_lambda_bedrock`、モデル ID が Lambda の環境変数 `MODEL_ID`
    - ログ：`aws_cloudwatch_log_group.chat_lambda`
    - state を保存する S3 バケットはスクリプトで作ったので、この一覧には含まれない
  - 月額試算
    - 前提：利用者 100 人 × 1 日 10 回 × 20 日 ＝ 20,000 回/月。Amazon Nova Lite（米国内のクロスリージョン推論・Standard）の単価は、100 万トークンあたり入力 $0.06・出力 $0.24
    - トークン数：出力は `maxTokens` により 1 回 512 が上限。入力は会話を続けると前のやり取りが加わる。1 回の会話で 3 問すると仮定すると、入力は 4 → 520 → 1,036 で、平均は約 520
    - 推論の月額：20,000 ×（520 × 0.06 ＋ 512 × 0.24）÷ 1,000,000 ＝ 約 $3.08（すべて 1 問目のように入力 4 なら約 $2.46）
    - そのほか（参考。無料利用枠を引く前）：Lambda は 20,000 回 × 4.661 秒 × 0.125 GB ＝ 約 11,650 GB 秒で約 $0.19、リクエスト料金が約 $0.004。API Gateway（REST）は 20,000 回で約 $0.07。CloudFront・S3・CloudWatch Logs・Cognito は、この規模ではわずか
    - 合計：月 約 $3.4。費用の大半は出力トークンで、会話が長くなるほど入力の費用が増える
- AI ツールを使った箇所と、自分で確かめた範囲：Claude Code に手順の解説と、ログ・terraform state list・Terraform の設定からの記録のまとめ、月額の計算の下書きを頼んだ。ログの値・401・ログイン画面は自分で確かめ、単価と計算は自分で検算した
- 気づき・疑問：回答が 512 トークンで切れた。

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

- 片付けの状況： ９後で行う（予定の時期：　12/14　）
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。
