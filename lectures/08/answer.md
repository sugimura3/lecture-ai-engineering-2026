# 第8回 解答

## 演習

<!-- 終わらなかった STEP は、空欄のままでかまいません。 -->

### STEP 1～3 の判定（合格／不合格）：

- 下表の通り、「STEP 1：合格」「STEP 2：不合格」「STEP 3：合格」となった。

| |STEP 1：ゲートを通し、run として記録する|STEP 2：テストは通るのに品質が落ちる変更を、ゲートで止める|STEP 3：元に戻して、ゲートを通す|
|:----|:----|:----|:----|
|[条件] |-|-|-|
|モデル|gemini-3.5-flash-lite|gemini-3.5-flash-lite|gemini-3.5-flash-lite|
|指示|b922c00126d0|f5b3ae3f5037|b922c00126d0|
|評価セット|data/eval/lec08_regression.jsonl v1|data/eval/lec08_regression.jsonl v1|data/eval/lec08_regression.jsonl v1|
|コミット|00042bb|00042bb（未コミットの変更あり）|00042bb|
|[段階0]|テストを実行します（LLM を呼びません）|テストを実行します（LLM を呼びません）|テストを実行します（LLM を呼びません）|
|-|31 passed in 5.27s|31 passed in 4.84s|31 passed in 6.34|
|ベースラインから変わったもの|なし（答えを決めるものは同じです。CI なら段階1を省けます）|指示（答えが変わりうるので、段階1で測る必要があります）|なし（答えを決めるものは同じです。CI なら段階1を省けます）|
|[段階1] |退行ケース 3 件で回答を作り、ルールで判定します（LLM を呼びます）|退行ケース 3 件で回答を作り、ルールで判定します（LLM を呼びます）|退行ケース 3 件で回答を作り、ルールで判定します（LLM を呼びます）|
|lec01-5steps|出典 ?  検索 ?  検索エラーなし ?  根拠の回 ?  → 合格（モデル応答 2 回・2.1 秒）|出典 ?  検索 ?  検索エラーなし ?  根拠の回 ?  → 不合格（モデル応答 2 回・2.7 秒）|出典 ?  検索 ?  検索エラーなし ?  根拠の回 ?  → 合格（モデル応答 2 回・2.3 秒）|
|lec02-lora |出典 ?  検索 ?  検索エラーなし ?  根拠の回 ?  → 合格（モデル応答 2 回・1.8 秒）|出典 ?  検索 ?  検索エラーなし ?  根拠の回 ?  → 不合格（モデル応答 2 回・2.1 秒）|出典 ?  検索 ?  検索エラーなし ?  根拠の回 ?  → 合格（モデル応答 2 回・2.1 秒）|
|lec03-loop |出典 ?  検索 ?  検索エラーなし ?  根拠の回 ?  → 合格（モデル応答 2 回・1.8 秒）|出典 ?  検索 ?  検索エラーなし ?  根拠の回 ?  → 不合格（モデル応答 3 回・3.8 秒）|出典 ?  検索 ?  検索エラーなし ?  根拠の回 ?  → 合格（モデル応答 2 回・1.8 秒）|
|[集計]|-|-|-|
|退行ケースの合格率|1.00（ベースライン 1.00 ± 0.00）|0.00（ベースライン 1.00 ± 0.00）|1.00（ベースライン 1.00 ± 0.00）|
|出典付与率|1.00（ベースライン 1.00 ± 0.00）|0.00（ベースライン 1.00 ± 0.00）|1.00（ベースライン 1.00 ± 0.00）|
|検索エラーの割合|0.00（ベースライン 0.00）|0.00（ベースライン 0.00）|0.00（ベースライン 0.00）|
|1回の質問のモデル応答|2.00（ベースライン 2.33）|2.33（ベースライン 2.33）|2.00（ベースライン 2.33）|
|1回の質問の時間|平均 1.9 秒・<br>中央値 1.8 秒・<br>最大 2.1 秒<br>（ベースライン 平均 2.6 秒）|平均 2.9 秒・<br>中央値 2.7 秒・<br>最大 3.8 秒<br>（ベースライン 平均 2.6 秒）|平均 2.0 秒・<br>中央値 2.1 秒・<br>最大 2.3 秒<br>（ベースライン 平均 2.6 秒）|
|[判定]|合格：退行ケースはすべて合格しました|不合格：退行ケースのうち 3 件が不合格です。この変更はゲートで止まります|合格：退行ケースはすべて合格しました|
|[run]|MLflow に記録しました（experiment: lec08-gate ／ run: 00042bb）|MLflow に記録しました（experiment: lec08-gate ／ run: 出典の指示なし）|MLflow に記録しました（experiment: lec08-gate ／ run: 元に戻した）|
|MLflow| | | |
|About this run| | | |
|Created at|12/12/2026, 04:37:44 PM|12/12/2026, 05:11:35 PM|12/12/2026, 05:31:49 PM|
|Created by|vscode|vscode|vscode|
|Experiment ID|1|1|1|
|Status|Finished|Finished|Finished|
|Run ID|3dcba6e1ee9445e1a351166a685bbc02|506dc61911c94ea383c677ddc53287e6|258a1432c102481ca77daba7bfa09ec2|
|Duration|21.2s|22.9s|23.8s|
|Source|gate.py<br>lec08<br>00042bb|gate.py<br>lec08<br>00042bb|gate.py<br>lec08<br>00042bb|
|Logged models|?|?|?|
|Registered prompts|?|?|?|
|Datasets| | | |
|-|None|None|None|
|Tags| | | |
|-|gate: pass<br>stopped_at: stage1|gate: fail<br>stopped_at: stage1|gate: pass<br>stopped_at: stage1|
|Registered models| | | |
|-|None|None|None|
|Description| | | |
|-|No description|？|No description|
|Metrics (12)| | | |
|Metric|Value|Value|Value|
|pass_rate|1|0|1|
|citation_rate|1|0|1|
|expected_lecture_rate|1|0|1|
|search_error_rate|0|0|0|
|requests_per_question|2|2.333333333|2|
|searches_per_question|1|1.333333333|1|
|latency_sec|1.88|2.856666667|2.04|
|latency_sec_median|1.82|2.71|2.06|
|latency_sec_max|2.07|3.76|2.31|
|input_tokens|7574|10325|7452|
|output_tokens|592|535|530|
|cost_usd|0.0037522|0.004435|0.0035606|
|Parameters (13)| | | |
|Parameter|Value|Value|Value|
|Model|gemini-3.5-flash-lite|gemini-3.5-flash-lite|gemini-3.5-flash-lite|
|instructions_sha|b922c00126d0|f5b3ae3f5037|b922c00126d0|
|tools_sha|a56c8c139d05|a56c8c139d05|a56c8c139d05|
|index_sha|600d7a3633d8|600d7a3633d8|600d7a3633d8|
|embedding_mode|gemini-embedding-001 (768次元)|gemini-embedding-001 (768次元)|gemini-embedding-001 (768次元)|
|rag_top_k|5|5|5|
|eval_set|data/eval/lec08_regression.jsonl v1|data/eval/lec08_regression.jsonl v1|data/eval/lec08_regression.jsonl v1|
|eval_set_sha|c30b872a05e2|c30b872a05e2|c30b872a05e2|
|judge|ルール判定（LLM 採点なし）|ルール判定（LLM 採点なし）|ルール判定（LLM 採点なし）|
|git_commit|00042bb|00042bb|00042bb|
|git_dirty|FALSE|TRUE|FALSE|
|repeat|1|1|1|
|model_version|gemini-3.5-flash-lite|gemini-3.5-flash-lite|gemini-3.5-flash-lite|
|-|-|-|-|
|第1回で説明された、AIエンジニアリングの5つの工程を教えてください。| | | |
|search_materials|-|-|-|
|query|AIエンジニアリング 5つの工程|AIエンジニアリング 5つの工程 第1回| |
|- page_id ①|lec01-main-p034|lec01-main-p034| |
|document_id|lec01-main|lec01-main| |
| lecture|1|1| |
|document_title|AIエンジニアリング概論とAIコーディング|AIエンジニアリング概論とAIコーディング| |
|section|AIエンジニアリングの基礎|AIエンジニアリングの基礎| |
|title|AI エンジニアリングは、 5 つの工程の繰り返し| AI エンジニアリングは、 5 つの工程の繰り返し| |
|page|34|34| |
|content|考え方 ①　モデルの周辺まで理解する|考え方 ①　モデルの周辺まで理解する| |
|distance|0.165683419|0.153653055| |
|- page_id ②|lec01-main-p054|lec01-main-p054| |
|document_id|lec01-main|lec01-main| |
|lecture|1|1| |
|document_title| AIエンジニアリング概論とAIコーディング| AIエンジニアリング概論とAIコーディング| |
|section|AIエンジニアリングの基礎|AIエンジニアリングの基礎| |
|title|AI エンジニアリングの基礎のまとめ|AI エンジニアリングの基礎のまとめ| |
|page|54|54| |
|content|AI エンジニアリングの基礎|AI エンジニアリングの基礎| |
|distance|0.179462001|0.165047377| |
|- page_id ③|lec01-main-p051|lec01-main-p037| |
|document_id|lec01-main| lec01-main| |
|lecture|1|1| |
|document_title|AIエンジニアリング概論とAIコーディング|AIエンジニアリング概論とAIコーディング| |
|section|AIエンジニアリングの基礎|AIエンジニアリングの基礎| |
|title|[4] デプロイ：作ったものを、使える状態にする|[1] 問題設定：まず入力と出力を決める| |
|page|51|37| |
|content|例題で考える<br>[4] デプロイ：作ったものを、使える状態にする|例題で考える<br>[1] 問題設定：まず入力と出力を決める| |
|distance|0.186261445|0.170485005| |
|- page_id ④|lec01-main-p053|lec01-main-p032|lec01-main-p053|
|document_id| lec01-main|lec01-main|lec01-main|
|lecture|1|1|1|
|document_title|AIエンジニアリング概論とAIコーディング|AIエンジニアリング概論とAIコーディング|AIエンジニアリング概論とAIコーディング|
|section|AIエンジニアリングの基礎|AIエンジニアリングの基礎|AIエンジニアリングの基礎|
|title|[5] 改善：実際は、行ったり来たりしながら前に進む'|AI エンジニアリングは「総合格闘技」である|[5] 改善：実際は、行ったり来たりしながら前に進む|
|page|53|32|53|
|content|例題で考える（別案）<br>[5] 改善：実際は、行ったり来たりしながら前に進む|考え方 ①　モデルの周辺まで理解する<br>AI エンジニアリングは「総合格闘技」である|例題で考える（別案）<br>[5] 改善：実際は、行ったり来たりしながら前に進む|
|distance|0.189190701|0.173601136|0.189190701|
|- page_id ⑤|lec01-main-p032|lec01-main-p051|lec01-main-p032|
|document_id|lec01-main|lec01-main|lec01-main|
|lecture|1|1|1|
|document_title|AIエンジニアリング概論とAIコーディング|AIエンジニアリング概論とAIコーディング|AIエンジニアリング概論とAIコーディング|
|section|AIエンジニアリングの基礎|AIエンジニアリングの基礎|AIエンジニアリングの基礎|
|title|AI エンジニアリングは「総合格闘技」である|[4] デプロイ：作ったものを、使える状態にする'|AI エンジニアリングは「総合格闘技」である|
|page|32|51|32|
|content|考え方 ①　モデルの周辺まで理解する<br>AI エンジニアリングは「総合格闘技」である|例題で考える<br>[4] デプロイ：作ったものを、使える状態にする|考え方 ①　モデルの周辺まで理解する<br>AI エンジニアリングは「総合格闘技」である|
|distance|0.194688365|0.175243691|0.194688365|



### STEP 2 で不合格になった原因（run の比較とトレースから分かったこと）：
- STEP 2 において、pass_rate、citation_rate がいずれも「0」となっている。
- その他の項目は、STEP 1 と差がない。
- 上記差異で、退行ケース3件すべてで「出典」「根拠の回」が求められなかった。

### 気づき・疑問：
- 「第1回で説明された、AIエンジニアリングの5つの工程を教えてください。」において、STEP 2でも極端にポイントのズレた動作はしていないことに気づいた。しかし、STEP 2で、出典・根拠の条件を満たさない変更が退行としていることが分かった。
- STEP 2 では、段階0のテスト（31件）は通過しているが、段階1のゲートで不合格となっており、プロンプト変更による品質低下を早期に食い止められる仕組みが機能していることが確認できた。




## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

### 取り組んだレベル：基礎 / 実装 / 発展
- 基礎

### やったこと：
- 下表の通り、モデルを gemini-3.1-flash-lite に変更してゲートを実行。

| |STEP 1：ゲートを通し、run として記録する|予備モデル①|②|③|
|:----|:----|:----|:----|:----|
|[条件] |-|-|-|-|
|モデル|gemini-3.5-flash-lite|gemini-3.1-flash-lite| | |
|指示|b922c00126d0|b922c00126d0| | |
|評価セット|data/eval/lec08_regression.jsonl v1|data/eval/lec08_regression.jsonl v1| | |
|コミット|00042bb|00042bb| | |
|[段階0]|テストを実行します（LLM を呼びません）|テストを実行します（LLM を呼びません）| | |
|-|31 passed in 5.27s|31 passed in 5.54s| | |
|ベースラインから変わったもの|なし（答えを決めるものは同じです。CI なら段階1を省けます）|モデル（答えが変わりうるので、段階1で測る必要があります）| | |
|[段階1] |退行ケース 3 件で回答を作り、ルールで判定します（LLM を呼びます）|退行ケース 3 件で回答を作り、ルールで判定します（LLM を呼びます）| | |
|lec01-5steps|出典 ?  検索 ?  検索エラーなし ?  根拠の回 ?  → 合格（モデル応答 2 回・2.1 秒）|出典 ?  検索 ?  検索エラーなし ?  根拠の回 ?  → 合格（モデル応答 2 回・8.0 秒）|出典 ?  検索 ?  検索エラーなし ?  根拠の回 ?  → 合格（モデル応答 2 回・5.5 秒）|出典 ?  検索 ?  検索エラーなし ?  根拠の回 ?  → 合格（モデル応答 2 回・7.5 秒）|
|lec02-lora |出典 ?  検索 ?  検索エラーなし ?  根拠の回 ?  → 合格（モデル応答 2 回・1.8 秒）|出典 ?  検索 ?  検索エラーなし ?  根拠の回 ?  → 合格（モデル応答 2 回・7.1 秒）|出典 ?  検索 ?  検索エラーなし ?  根拠の回 ?  → 合格（モデル応答 2 回・3.1 秒）|出典 ?  検索 ?  検索エラーなし ?  根拠の回 ?  → 合格（モデル応答 2 回・10.6 秒）|
|lec03-loop |出典 ?  検索 ?  検索エラーなし ?  根拠の回 ?  → 合格（モデル応答 2 回・1.8 秒）|出典 ?  検索 ?  検索エラーなし ?  根拠の回 ?  → 合格（モデル応答 2 回・6.5 秒）|出典 ?  検索 ?  検索エラーなし ?  根拠の回 ?  → 合格（モデル応答 2 回・2.5 秒）|出典 ?  検索 ?  検索エラーなし ?  根拠の回 ?  → 合格（モデル応答 2 回・8.3 秒）|
|[集計]|-|-|-|-|
|退行ケースの合格率|1.00（ベースライン 1.00 ± 0.00）|1.00 ± 0.00（ベースライン 1.00 ± 0.00）| | |
|出典付与率|1.00（ベースライン 1.00 ± 0.00）|1.00 ± 0.00（ベースライン 1.00 ± 0.00）| | |
|検索エラーの割合|0.00（ベースライン 0.00）|0.00（ベースライン 0.00）| | |
|1回の質問のモデル応答|2.00（ベースライン 2.33）|2.00（ベースライン 2.33）| | |
|1回の質問の時間|平均 1.9 秒・<br>中央値 1.8 秒・<br>最大 2.1 秒<br>（ベースライン 平均 2.6 秒）|平均 6.6 秒・<br>中央値 7.1 秒・<br>最大 10.6 秒<br>（ベースライン 平均 2.6 秒）| | |
|[判定]|合格：退行ケースはすべて合格しました|合格：退行ケースはすべて合格しました| | |
|[run]|MLflow に記録しました（experiment: lec08-gate ／ run: 00042bb）|MLflow に記録しました（experiment: lec08-gate ／ run: 予備モデル）| | |
|-|-|-|-|-|
|MLflow| | | | |
|About this run| | | | |
|Created at|12/12/2026, 04:37:44 PM|12/12/2026, 03:55:15 PM| | |
|Created by|vscode|vscode| | |
|Experiment ID|1|1| | |
|Status|Finished|Finished| | |
|Run ID|3dcba6e1ee9445e1a351166a685bbc02|5ea14c5fff964f68accb06954ee39e12| | |
|Duration|21.2s|1.7min| | |
|Source|gate.py<br>lec08<br>00042bb|gate.py<br>lec08<br>00042bb| | |
|Logged models|?|?| | |
|Registered prompts|?|?| | |
|Datasets| | | | |
|-|None|None| | |
|-|-|-| | |
|Tags|gate: pass<br>stopped_at: stage1|gate: pass<br>stopped_at: stage1| | |
|-|-|-| | |
|Registered models|None|None| | |
|-|-|-| | |
|Description|No description|No description| | |
|-|-|-| | |
|Metrics (12)| | | | |
|Metric|Value|Value| | |
|pass_rate|1|1| | |
|citation_rate|1|1| | |
|expected_lecture_rate|1|1| | |
|search_error_rate|0|0| | |
|requests_per_question|2|2| | |
|searches_per_question|1|1| | |
|latency_sec|1.88|6.56| | |
|latency_sec_median|1.82|7.07| | |
|latency_sec_max|2.07|10.55| | |
|input_tokens|7574|21873| | |
|output_tokens|592|2154| | |
|cost_usd|0.0037522|0.00869925| | |
|pass_rate_std|-|0| | |
|citation_rate_std|-|0| | |
|Parameters (13)| | | | |
|Parameter|Value|Value| | |
|Model|gemini-3.5-flash-lite|gemini-3.1-flash-lite| | |
|instructions_sha|b922c00126d0|b922c00126d0| | |
|tools_sha|a56c8c139d05|a56c8c139d05| | |
|index_sha|600d7a3633d8|600d7a3633d8| | |
|embedding_mode|gemini-embedding-001 (768次元)|gemini-embedding-001 (768次元)| | |
|rag_top_k|5|5| | |
|eval_set|data/eval/lec08_regression.jsonl v1|data/eval/lec08_regression.jsonl v1| | |
|eval_set_sha|c30b872a05e2|c30b872a05e2| | |
|judge|ルール判定（LLM 採点なし）|ルール判定（LLM 採点なし）| | |
|git_commit|00042bb|00042bb| | |
|git_dirty|FALSE|FALSE| | |
|repeat|1|3| | |
|model_version|gemini-3.5-flash-lite|gemini-3.1-flash-lite| | |


### 結果：
- モデルを「gemini-3.1-flash-lite」としても、「pass_rate」「citation_rate」等差異のない結果となり、3回の反復でもばらつきも見られなかった。
- ただ、一回の質問時間が大きく増加し、3回実行したこともあり総所要時間（Duration=1.7min）や合計トークン数・コスト（cost_usd=0.008699）も増加した。

### 気づき・疑問：
- 上記の通り、下位モデルでも応答時間の増加や反復実行のコストを許容すれば同等の合格率・出典付与率を得られることが分かった。
- しかし、より難易度の高いタスクやケース数が増えた場合において、速度やコストを犠牲にしても同様の品質を維持できるかは気になった。
