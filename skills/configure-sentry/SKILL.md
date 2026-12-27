---
name: configure-sentry
description: "Set up or change Sentry error monitoring in an app — initialization in every runtime (server, edge, browser), environment and release tags that really reach the code, shared options that callers override, noise filters and redaction in beforeSend tested against pre-send event fixtures, and every captureException path a filter must cover — and read Sentry events and usage correctly before acting on them. Use when the user asks to add, configure, fix, or tune Sentry, filter noisy errors, mask URLs or secrets in events, fix the environment tag, estimate or reduce event volume, rename a Sentry project, or investigate a Sentry issue such as an error with no stack, a JSON SyntaxError, or errors right after a release."
---

# configure-sentry

アプリに Sentry を入れる・設定を変える・届いたイベントを読むときのスキル。**どの経路から何が送られているかを先に洗い出し、送信前のイベントでテストしてから**フィルタや伏せ字を変える。

Sentry の手戻りは、ほとんどが「見えている 1 か所だけを直した」ことで起きる。3 つあるランタイムの 1 つだけ初期化を直す。フィルタを足したが、そのイベントはフィルタを通らない経路から送られていた。画面に出るスタックを見て条件を書いたが、送信前のイベントは別の姿だった。環境変数を CI で渡したが、アプリのどこでも読んでいなかった。どれも、送信の経路と送信前の姿を先に確かめれば防げる。

## いつ発動するか

次のいずれかに該当する場合に使う:

- 「Sentry を入れて」「Sentry の設定を直して」と依頼された
- 「このエラーを Sentry に送らないで」「ノイズを減らして」と依頼された
- 「URL やトークンを Sentry に出さないで」と依頼された
- environment や release のタグがおかしい、送信量を見積もりたい・減らしたい
- Sentry のプロジェクトのスラグを変える
- Sentry の Issue を調べる（stack の無いエラー、JSON の `SyntaxError`、リリース直後に増えたエラーなど）

失敗の原因を探す一般的な手順は `investigate-failure` に従う。本スキルは Sentry に固有の判断に集中する。

## 参照ファイルの選択

| 状況 | 参照ファイル |
| --- | --- |
| 初期化・environment・共有設定・プロジェクトのスラグを変える | `rules/setup.md` |
| ノイズフィルタ・伏せ字（`beforeSend` など）を足す・直す | `rules/filters.md` |
| 届いたイベントや送信量を読む、Issue を調べる | `rules/events.md` |

## 手順

### 1. 送信の経路を洗い出す

変更の前に、次を列挙する。

- Sentry を初期化しているランタイム（Next.js なら node・edge・browser の 3 つ）と、それぞれの初期化ファイル
- `captureException` / `captureMessage` の呼び出し箇所すべて（ErrorBoundary、`handleError`、手で送っている箇所）
- 共有の設定（`SENTRY_DEFAULT_OPTIONS` など）と、それを使っている呼び出し側

1 か所だけを直すと、残りの経路が抜けたままになる。洗い出した結果は、プロジェクトの `CLAUDE.md` に残すことを提案する。

### 2. 変更の種類に応じて読む

上の表のファイルを読み、その手順で変更する。

### 3. 送信前のイベントでテストする

フィルタや伏せ字の条件は、Sentry の画面に出る姿ではなく、送信前のイベントを再現したフィクスチャでテストする（`rules/filters.md`）。

### 4. 本番の届き方で確かめる

リリースした後に、environment の内訳と、対象のイベントが期待どおりに落ちている・伏せられていることを Sentry 上で確かめる。確かめられなかったことは報告に「未確認」と書く。

## 出力フォーマット

```markdown
## 送信の経路
| ランタイム / 経路 | 初期化・送信の場所 | 今回の変更の対象か |
| --- | --- | --- |
| <browser / server / ErrorBoundary など> | <ファイル> | 対象 / 対象外（理由） |

## テスト
- <フィクスチャの種類>: <確かめたこと>

## 未確認
- <リリース後に Sentry 上で確かめること>（無ければ「なし」）
```

## 拡張ガイド（将来の作業者向け）

- 新しい観点は、まず既存の 3 ファイルへの追記で済まないかを検討する。ファイルを増やしたら「参照ファイルの選択」の表にも行を足す
- 特定のプロジェクトの Sentry のプロジェクト名・Issue ID・共有設定のファイルの場所は、そのプロジェクトの `CLAUDE.md` に置く
