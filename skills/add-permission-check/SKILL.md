---
name: add-permission-check
description: "Add or change an authorization check — who may perform which operation, by role, plan, ownership, or relationship — without blocking legitimate operations or leaving a path open. Writes a subject-by-operation permission table and agrees on it before coding (operations found by searching the actions and buttons, not by screen), enumerates every caller of a changed decision function, puts the check in each loader, action, or endpoint rather than in a screen, layout, or middleware alone, re-derives related IDs on the server instead of trusting form values, runs checks that can fail before the first write, and builds the tests from the table. Use when the user asks to restrict, block, or allow an operation for some users, add a permission, role, or plan check, decide who may call a new API route, move an auth check to another layer such as from a loader to middleware, or change a function that decides access."
---

# add-permission-check

誰がどの操作をしてよいかを判定する処理（権限・プラン・所有者・取引関係による制限）を足す、または変えるときのスキル。**正当な操作を塞がず、別の経路を開けたままにしない**ことを、実装の前に表で決め、テストで固定する。

権限の変更の手戻りは、ほとんどが「塞ぐ側だけを考えた」ことで起きる。画面の単位で止めて、同じ相手へ送れる別の画面が漏れる。送信をまとめて止めて、取り消しまで止める。判定関数を直して、同じ関数を呼ぶ別のルートの挙動が変わる。片方の立場だけを確かめて「この利用者はここに来られない」と決める。どれも、実装の前に「主体 × 操作」を表にすれば見える。

## いつ発動するか

次のいずれかに該当する場合に使う:

- 「〜の企業（ユーザー）には〜させないで」「〜のプランでは止めて」「〜だけ許可して」と依頼された
- 権限・ロール・プランの判定を追加・変更するよう依頼された
- 新しい API ルートやエンドポイントを作り、誰が呼べるかを決める必要がある
- 認証・認可の確認を別の層へ移す（loader から middleware へ、画面から API へなど）
- 権限やプランを判定する関数そのものを変える

フレームワーク固有の「どこに置けば迂回されないか」は、`review-pr` の `rules/security/` にある観点と同じ考え方に立つ。本スキルは、実装の前に何を決め、何をテストするかに集中する。ログイン・ログアウト・セッションの維持そのものの不具合（Cookie の付け外し、ログイン画面への送り方）は扱わない。

## 参照ファイルの選択

| 状況 | 参照ファイル |
| --- | --- |
| どの変更でも（最初に必ず読む） | `rules/permission-table.md` |
| 判定をどこに置くか、書き込みとの順番を決める | `rules/enforcement.md` |
| テストを書く、既存の判定を別の層へ移す | `rules/tests.md` |

## 手順

### 1. 許可表を作って合意する

`rules/permission-table.md` に従い、「主体 × 操作」の表を作る。操作の列は画面ではなく、対象の相手へ書き込む action とボタンを検索して埋める。取り消し・削除・退会のように利用者が抜けるための操作は別の行にする。

表は実装の前にユーザーへ示し、合意を取る。表が無いまま実装すると、どこまで止めるかの判断がコードの中に散り、レビューでも確かめようがない。

### 2. 判定関数を変えるなら呼び出し元を洗い出す

既存の判定関数を変える場合は、その関数をリポジトリ全体で検索し、呼び出し元をすべて挙げる。それぞれで挙動が変わるか・変わってよいかを表に足す。直したかった画面だけを見ると、同じ関数を使う CSV 出力や別の API の挙動が黙って変わる。

### 3. 判定を置く場所と順番を決める

`rules/enforcement.md` を読み、判定を各 loader / action / エンドポイントに置く。画面に導線を出さないこと、レイアウトや middleware だけで止めることを制限とみなさない。失敗しうる判定と取得は、最初の書き込みより前に置く。

### 4. テストを表から作る

`rules/tests.md` に従い、許可表の行をそのままテストの表にする。拒否されることだけでなく、許可されるべき操作が通ることも同じ表で確かめる。

### 5. PR 本文に表と確認結果を書く

許可表、手順 2 で挙げた呼び出し元とそれぞれの期待値、確かめられなかった経路を PR 本文に書く。レビュアーは表を見て、漏れている主体や操作を指摘できる。

PR 本文の組み立ては `create-pr` に従う。リポジトリに PR テンプレートがあれば、その節構成を崩さず、許可表と呼び出し元の表は変更内容を説明する節（「概要」「変更内容」など）の中に置き、確かめられなかった経路は確認結果を書く節に入れる。テンプレートが無ければ、下の出力フォーマットの 3 節を概要の後に並べる。

## 出力フォーマット

実装の前にユーザーへ示す表と、PR 本文に書く内容の形式。

```markdown
## 許可表
| 主体 | 操作（action / ボタン） | 現在 | 変更後 | 理由 |
| --- | --- | --- | --- | --- |
| <主体> | <操作> | 許可 | 拒否 | <理由> |

## 判定関数の呼び出し元
| 呼び出し元 | 変更後の期待値 |
| --- | --- |
| <ルート・関数> | <変わらない / 拒否になる など> |

## 確かめられなかった経路
- <経路> — <理由>（無ければ「なし」）
```

## 拡張ガイド（将来の作業者向け）

- 新しい観点は、まず既存の 3 ファイルへの追記で済まないかを検討する。ファイルを増やしたら「参照ファイルの選択」の表にも行を足す
- 特定のプロジェクトのルート名・関数名・プラン名は書かない。プロジェクト固有の許可表やプランの一覧は、そのプロジェクトの `CLAUDE.md` か `.claude/skills/` に置く
