---
name: update-prs-after-merge
description: "After one of the user's pull requests is merged, bring every other open pull request that targets the same base up to date — list them (including ones in other directories when the merged PR moved or renamed files), merge in or rebase onto the new base, run the project's pre-push checks including a build where they call for one, confirm stacked PRs were retargeted, and report the result without merging any of them. Use when the user says a PR was merged or has landed, asks to merge a PR while other PRs of theirs are open against the same base, or asks to update, sync, or rebase the remaining PRs after a merge. GitHub showing a PR as mergeable, and its earlier green CI, do not cover the newly merged change."
---

# update-prs-after-merge

自分の PR を 1 本マージした後に、同じベースに向いたほかの開いている PR を最新のベースに追従させ、壊れていないことを確かめるスキル。**残りの PR はマージしない。** 更新と確認の結果をユーザーに返して終わる。

マージした後の手戻りは、残りの PR を放っておくことで起きる。重ねていた PR が squash マージの後にコンフリクトしたまま止まる。ファイルを移した PR が入った後、古いパスを参照する別の PR が、GitHub 上は「マージ可能」のまま型チェックを壊す状態になる。どちらも、マージした時点で残りの PR を更新すれば防げる。

## いつ発動するか

次のいずれかに該当する場合に使う:

- 「#N をマージした」「マージされた」と伝えられた
- PR のマージを頼まれ、同じベースに向いたほかの自分の PR が開いている（マージそのものはユーザーの依頼の範囲で行い、残りの PR には本スキルの手順だけを行う）
- 「残りの PR を最新にして」「後続の PR を rebase して」と依頼された

PR を新しく作る手順、重ね方とベースの決め方は `create-pr`（`rules/split-and-stack.md`）が担う。

## 手順

### 1. 対象を洗い出す

マージした PR のベースブランチに向いた、自分の開いている PR を一覧にする。

- 重ねていた PR（マージした PR のブランチをベースにしていたもの）
- 同じディレクトリ・同じファイルに触る PR
- マージした PR がファイルの移動・改名・export の削除を含む場合は、**触るディレクトリが違う PR もすべて**。移したファイルを古いパスで参照するテストや import は、git のコンフリクトにならない

一覧をユーザーに示し、返事を待たずに手順 2 へ進む。ここまでの作業は取り込みとチェックだけで、push はチェックが通った PR に限るため、待たなくても取り返しのつかない変更にはならない。一覧に入れるべきでない PR があれば、ユーザーは途中で止められる。

### 2. 最新のベースを取り込む

- ほかの人も使っているブランチには、ベースをマージで取り込む
- 自分だけが使うブランチは rebase してよい。マージした PR が squash マージされていて、そのブランチが元のコミットを持っている（重ねていた）場合は、`create-pr` の `rules/split-and-stack.md` にある `git rebase --onto` の形で後続のコミットだけを載せ替える
- rebase した後の push は `git push --force-with-lease` を使う。ほかの人の push を消さないため

### 3. push 前の確認を通す

`create-pr` の `rules/before-push.md` に従ってチェックを実行する。マージした PR がファイルの移動や export の削除を含む場合は、そこに書かれているとおりビルドまで実行する。

GitHub の「マージ可能」の表示は、git のコンフリクトが無いことしか示さない。PR に付いている CI の成功も、マージした PR が入る前のベースに対する結果である。コンフリクトが無くても、取り込んだ状態でチェックを通してから push する。

チェックが失敗した PR、または取り込みでコンフリクトした PR は push しない。失敗の内容（どのチェックの、どのファイルか）を報告して、ユーザーの指示を待つ。古いパスを直すなどの修正は、その PR の中身を変えることになり、本スキルの範囲を超えるため。ほかの PR の作業は続けてよい。

### 4. ベースの付け替えを確かめる

重ねていた PR は、ベースがデフォルトブランチ（または統合ブランチ）に付け替わっているかを確かめる。先行のブランチがマージ後に削除されると GitHub が自動で付け替えるが、削除されない設定では付け替わらないため、手で変える。

### 5. 結果を報告する

残りの PR はマージしない。マージするかどうかは、レビューと CI の結果を見てユーザーが決める。

## 出力フォーマット

```markdown
## マージ後に更新した PR
| PR | 取り込み方 | チェック | 結果 |
| --- | --- | --- | --- |
| #N | マージ / rebase --onto | <実行したコマンド> | 通過して push / 失敗のため push せず（内容） |

## 更新しなかった PR
- #N — <理由>（無ければ「なし」）

## 実行できなかったチェック
- <チェック> — <理由>（無ければ「なし」）
```

## 拡張ガイド（将来の作業者向け）

- チェックの種類を足すときは、本スキルではなく `create-pr` の `rules/before-push.md` に足す。push 前の確認を 2 か所に書くと、片方だけが直される
- 重ね方・ベースの決め方は `create-pr` の `rules/split-and-stack.md` が正。本スキルには、マージした後に行うことだけを書く
