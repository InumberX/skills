---
name: implement-llm-feature
description: "Build or change an app feature that calls an LLM — summaries, extraction, suggested values for form fields, or chat — so that its output is complete and fits the screen: map each output field to the input it fills one to one before writing the prompt and schema, keep a structured-output schema small enough for the provider to compile, accept a result only after checking the stop reason was not the token limit (thinking often counts toward it), scope formatting instructions to the fields they apply to, pass display names alongside internal IDs and check one real model response for leftover IDs, match provider errors against messages actually observed, and give every wait on the model or an agent run a time limit and a way out. Use when the user asks to add, fix, or tune an AI or LLM feature in an app, write or change a prompt or JSON schema for structured outputs, says an AI summary or suggestion is cut off, wrong, or filled into the wrong field, or says a chat or agent run hangs."
---

# implement-llm-feature

アプリの中で LLM を呼ぶ機能（要約、抽出、入力欄の候補、対話）を作る・直すときのスキル。**出力が途中で切れていないこと、正しい項目に入ること、内部の印が画面に出ないこと**を、偽の応答ではなく実際のモデルの応答で確かめてから完了にする。

LLM の機能の手戻りは、偽の応答を使うテストが通った後に見つかる。偽の応答はスキーマどおりの値を返すため、出力の上限で切れる、項目の対応が入れ替わる、内部の ID が本文に残る、という不具合を再現しない。プロバイダーの API の使い方そのもの（モデル名、パラメーター、SDK）は、各プロバイダーのドキュメントと、あれば専用のスキル（Claude なら `claude-api`）に従う。本スキルは、アプリの機能として出力を受け取るまでの確認に集中する。

## いつ発動するか

次のいずれかに該当する場合に使う:

- 「AI で要約・抽出・候補を出す機能を作って」と依頼された
- LLM へのプロンプトや、structured outputs の JSON スキーマを書く・直す
- 「AI の要約が途中で切れる」「候補が違う欄に入る」「出力に変な記号が出る」と報告された
- 対話やエージェントの実行が止まったまま戻らない

## 参照ファイルの選択

| 状況 | 参照ファイル |
| --- | --- |
| 項目の対応表、プロンプト、スキーマを書く | `rules/prompt-and-schema.md` |
| 出力を受け取る処理、エラーの判定、待ち時間の上限 | `rules/response.md` |

## 手順

### 1. 出力の項目と画面の対応表を作る

生成した結果を既存の入力欄や表示に入れるなら、プロンプトを書く前に「出力の項目名」と「画面のラベル・入力欄」の対応表を作り、1 対 1 で照合する（`rules/prompt-and-schema.md`）。対応表は PR の本文に載せる。

### 2. プロンプトとスキーマを書く

対応表から、プロンプトとスキーマを書く。整形の指示は効かせたい項目だけに書き、スキーマは同じ形の項目を 1 つの型にまとめる。

### 3. 出力を受け取る処理を書く

停止の理由を確かめてから結果を採用し、エラーの判定は実際の文言で書き、待ちには上限を付ける（`rules/response.md`）。

### 4. 実際のモデルで 1 件通して確かめる

偽の応答を使うテストに加えて、実際のモデルを呼ぶ通しの確認を 1 件以上行い、次を見る。

- 停止の理由が出力の上限ではない
- 対応表どおりの項目に値が入っている
- 本文に内部の印や ID が残っていない

この確認ができなかったときは、報告に「実際のモデルでは未確認」と書く。

## 出力フォーマット

```markdown
## 項目の対応
| 出力の項目 | 画面のラベル・入力欄 |
| --- | --- |
| <項目名> | <ラベル> |

## 実際のモデルでの確認
- モデル・入力: <使ったモデルと、入力の種類>
- 停止の理由: <end_turn / stop など>
- 確かめたこと: <項目の対応、内部の印が残っていないこと>
```

## 拡張ガイド（将来の作業者向け）

- 新しい観点は、まず既存の 2 ファイルへの追記で済まないかを検討する。ファイルを増やしたら「参照ファイルの選択」の表にも行を足す
- 特定のプロジェクトのプロンプトの置き場所、使っているモデル、項目の対応表は、そのプロジェクトの `CLAUDE.md` に置く
