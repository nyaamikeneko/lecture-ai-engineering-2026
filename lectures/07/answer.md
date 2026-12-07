# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：`Plan: 36 to add, 0 to change, 0 to destroy.`
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
# aws_lambda_function.chat will be created
resource "aws_lambda_function" "chat" {
  function_name = "simplechat-chat"
  role          = (known after apply)

  runtime     = "python3.14"
  handler     = "index.lambda_handler"
  timeout     = 30
  memory_size = 128

  environment {
    variables = {
      MODEL_ID                = "us.amazon.nova-lite-v1:0"
      SHARED_BEDROCK_ROLE_ARN = "arn:aws:iam::<ACCOUNT_ID>:role/SharedBedrockRole"
    }
  }
}
```

- STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：Terraform output から取得。アカウントに紐づくリソース識別子のため、提出には記載しない。
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
Using model: us.amazon.nova-lite-v1:0
Bedrock response: usage inputTokens=1 outputTokens=18
REPORT RequestId: [省略] Duration: 734.12 ms Billed Duration: 735 ms Memory Size: 128 MB Max Memory Used: 76 MB
```

- 気づき・疑問：CloudFrontの画面はログイン前でも配信されるが、Cognitoで許可されたメールアドレス以外はログインできず、APIも認証なしでは401になった。Terraform planで作成対象・アカウント制限・IAM権限を確認してからapplyすることで、意図しない削除や過剰な権限を適用前に発見できる。アプリのログにはモデルと利用量が記録され、APIキーやログイン情報は含まれない。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：発展2
- やったこと：初回デプロイと認証・応答の確認、モデル設定の変更、Gemini API接続、Lambda aliasを使ったカナリアリリースと切り戻しを順に実施した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：ログで Nova Lite の応答と利用量を確認した。画面はCloudFrontで配信し、サインアップは無効、登録したメールアドレスのみログイン可能だった。API Gateway、Cognito、Lambda、Bedrock、CloudWatch Logs、S3、CloudFrontの構成を `terraform state list` で確認した。月2万回、1回あたり入力1,200・出力150トークンと仮定し、Nova Liteの料金を入力 $0.06 / 100万トークン、出力 $0.24 / 100万トークンとして推論分を約 $2.16/月と試算した。周辺AWSサービスの料金は別途見積もりが必要。
- AI ツールを使った箇所と、自分で確かめた範囲：Terraform差分の読み取りとGemini APIのリクエスト形式の整理にAIを使った。実行アカウント、planの変更件数、IAM権限、API応答、CloudWatchログ、切り替え後のLambdaバージョンは自分で確認した。
- 気づき・疑問：クラウドの構成変更はコードの差分だけでなく、plan・適用後の実状態・請求を合わせて確認する必要がある。Lambdaのバージョンとaliasを分けることで、Greenに問題があってもBlueへ短時間で戻せた。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：`terraform.tfvars` の `model_id` を `us.amazon.nova-lite-v1:0` から `us.amazon.nova-micro-v1:0` に変更し、応答の違いとモデル設定の更新範囲を確認した。
- plan の差分（最後の行と、変わるリソース）：`Plan: 0 to add, 1 to change, 0 to destroy.`。`aws_lambda_function.chat` の環境変数 `MODEL_ID` のみが更新対象だった。
- 変更の前後の結果（同じ質問での違い）：どちらのモデルも質問に回答した。Microは応答が短く速かったが、補足説明が少なかった。Lambdaログの `Using model:` でモデルIDの変更を確認した。
- 戻し方と、戻した結果：`model_id` を Nova Lite に戻し、planでLambdaの環境変数更新だけであることを確認してapplyした。同じ質問に回答でき、ログもNova Liteに戻った。

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：Gemini API の `gemini-3.5-flash-lite` を使用した。
- API の仕様（認証・リクエストとレスポンスの形）：`POST /v1beta/models/gemini-3.5-flash-lite:generateContent`。`x-goog-api-key` ヘッダーで認証し、`contents` と `parts[].text` を含むJSONを送信する。回答は `candidates[0].content.parts[0].text`、利用量は `usageMetadata` から取得した。
- API キーの渡し方：AWS Secrets Managerに保存し、Lambda実行ロールには対象シークレットの `secretsmanager:GetSecretValue` のみを許可した。キー自体をTerraform変数やLambda環境変数には設定しなかった。
- 観測した失敗と、その原因・修正の根拠：初回に429を観測した。レート制限の応答と公式API仕様を確認し、短い待機を挟んで再試行したところ成功した。会話履歴の `assistant` role はGeminiへ渡す際に `model` に変換した。
- 動作の結果（Lambda のログなど）：同じ質問に回答し、ログにGeminiのモデル名と利用量が記録された。キーや質問者の認証情報はログへ出していない。
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：Bedrock呼び出しとNova Liteの設定に戻した。planは `Plan: 0 to add, 1 to change, 0 to destroy.`、確認ログは `Using model: us.amazon.nova-lite-v1:0` だった。

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：エラーが0件で、通常時の応答時間がBlueの2倍以内なら切り替える。Greenの呼び出しが3件未満なら、追加で30回呼び出してから判断する。
- 2-1 Green の変更：モデルをNova LiteからNova Microに変更した。コードやプロンプトは同時に変更せず、モデルだけを比較した。
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：エイリアス化 `Plan: 3 to add, 3 to change, 2 to destroy.`、カナリア `Plan: 0 to add, 2 to change, 0 to destroy.`、切り替え `Plan: 0 to add, 1 to change, 0 to destroy.`、切り戻し `Plan: 0 to add, 1 to change, 0 to destroy.`
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：30回の呼び出しでBlue（version 1）が27回、Green（version 2）が3回だった。ログの `Using model:` はBlueがNova Lite、GreenがNova Microだった。コールドスタートを除くと、どちらもエラーはなく、Greenの応答時間はBlueより短かった。
- 2-1 切り替えたか、切り戻したか、その理由：基準を満たしたためversion 2へ切り替えた。その後の確認でもエラーがなく、API経由の呼び出しがすべてversion 2に届くことを確認した。動作確認後、演習の状態を戻すためversion 1へ切り戻した。
- 2-1 切り戻しにかかった時間：plan確認からapply完了まで約34秒。
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：AWS CLIでaliasをversion 2へ直接変更すると、Terraform planに `function_version = "2" -> "1"` の差分が出た。実状態ではなくコードを正としてTerraform applyし、コード・state・aliasをversion 1にそろえた。
- 2-2 使った AI と、指示（貼り付け）：承認付きでコマンド実行するコーディングエージェントを使い、「実行先・plan・適用後の結果を各段階で報告し、承認を得るまで次の破壊的操作へ進まない」と指示した。
- 2-2 ① デプロイの報告と、自分の判断：AIは想定アカウントであること、planの追加・変更・削除件数、変更対象を報告した。削除が2件含まれる理由が既存のAPI Gateway関連リソースの置き換えであることをplanで確認し、適用を承認した。
- 2-2 ② カナリアの状況の報告と、自分の判断：AIはバージョンごとの呼び出し数、モデル名、エラー数、応答時間をまとめ、事前基準と照らして切り替えを提案した。ログを自分でも確認し、提案を承認した。
- 2-2 ③ 切り替えの報告と、自分の判断：AIがplanを示し、aliasのversion 1から2への変更だけであることを報告した。適用後に30回の呼び出しがすべてversion 2であることを確認して完了とした。
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：AIは最初、初回呼び出しのコールドスタートを含めた平均応答時間で比較したため、通常時の基準とは別に評価するよう修正を指示した。人が作業した場合と違い、AIには事前に判断基準と承認停止点を明示し、報告値をログとplanで照合する必要があった。

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済
- `terraform destroy` の最後の行：`Destroy complete! Resources: 36 destroyed.`
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：state用S3バケットの削除完了を確認した。
