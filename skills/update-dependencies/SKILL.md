---
name: update-dependencies
description: "Update dependencies or handle a dependency update pull request, such as one from Dependabot or Renovate — choose a target version the registry policy allows (a minimum release age) and that no other package pins, read the release notes for breaking or reclassified rules, check that the project actually uses what the update is said to fix, check the base branch before blaming the updated package when CI fails, fix resolution problems in the package manager's own config rather than hooks the update bot ignores, split code changes the update forces into their own PR, carry a fix to the same update in sibling repositories, and verify that a pinned cross-repository dependency really contains the change. Use when the user asks to update, upgrade, or bump a package, runtime, or base image, to review, fix, or merge a dependency update PR, says a dependency update broke CI or lint, or asks to add an ecosystem to dependabot.yml."
---

# update-dependencies

依存パッケージ・ランタイム・ベースイメージを更新するとき、または更新の PR（Dependabot など）を直す・レビューする・マージするときのスキル。**更新先の版を決め、影響を確かめ、同じ更新を受けるほかのリポジトリまで揃える**ところまでを扱う。

依存更新の手戻りは、ほとんどが「更新したパッケージだけを見た」ことで起きる。ほかのパッケージが固定している版を単独で上げて 2 つの版が入る。CI が落ちた原因をベースブランチ側の変更と取り違える。片方のリポジトリの更新 PR だけを直して、同じ更新を受けた別のリポジトリが落ちたまま残る。どれも、更新の前後に見る場所を決めておけば防げる。

## いつ発動するか

次のいずれかに該当する場合に使う:

- 「〜を最新にして」「〜を上げて」「依存を更新して」と依頼された
- Dependabot・Renovate などの更新 PR を直す・レビューする・マージするよう依頼された
- 「依存を更新したら CI（lint・テスト・ビルド）が落ちた」と言われた
- ランタイムやベースイメージのメジャーを上げる
- `dependabot.yml` に設定を足す

CI の失敗の原因を探す一般的な手順は `investigate-failure`、push 前に通すチェックは `create-pr` の `rules/before-push.md` に従う。本スキルは、依存の更新に固有の判断に集中する。

## 参照ファイルの選択

| 状況 | 参照ファイル |
| --- | --- |
| 更新先の版を決める（毎回読む） | `rules/version.md` |
| 影響を調べる、PR 本文やコメントに更新の効果・サポート状況を書く | `rules/impact.md` |
| CI が落ちた、直す、ほかのリポジトリへ揃える、`dependabot.yml` を変える | `rules/fix.md` |

## 手順

### 1. 更新先の版を決める

`rules/version.md` に従い、レジストリの公開日の制限と、ほかのパッケージによる版の固定を確かめてから、更新先を決める。最新版を決め打ちしない。

### 2. 影響を調べる

`rules/impact.md` に従い、メジャー更新ではリリースノートの破壊的変更とルールの分類の変更を読み、プロジェクトがその変更点を実際に使っているかを検索する。

### 3. 更新して、チェックを通す

更新し、`create-pr` の `rules/before-push.md` のチェック（依存の更新では lockfile を含めた標準チェック一式）を通す。CI が落ちたら、更新したパッケージを疑う前に `rules/fix.md` の「CI が落ちたら」を読む。

### 4. 直すコードを分ける

更新に伴ってアプリのコードを直す必要があれば、`rules/fix.md` に従い、依存の更新とは別の PR にできないかを先に検討する。

### 5. 同じ更新を受けるほかのリポジトリを揃える

同じ依存を持つリポジトリがあれば、`rules/fix.md` の「ほかのリポジトリの同じ更新」に従い、そちらの更新 PR にも同じ修正が要るかを確かめる。

## 出力フォーマット

```markdown
## 更新した依存
| パッケージ | 現在 | 更新先 | 決め方 |
| --- | --- | --- | --- |
| <名前> | <版> | <版> | 最新 / 公開日の制限で <版> / <固定元> に合わせて <版> |

## 影響
- リリースノートで確かめた変更: <内容>（無ければ「なし」）
- プロジェクトでの使用箇所: <検索の結果>

## ほかのリポジトリ
- <リポジトリ>: <同じ修正が要る / 要らない / 未確認>（無ければ「なし」）
```

## 拡張ガイド（将来の作業者向け）

- 新しい観点は、まず既存の 3 ファイルへの追記で済まないかを検討する。ファイルを増やしたら「参照ファイルの選択」の表にも行を足す
- 特定のプロジェクトのビルド設定（lockfile から生成するハッシュ、特定のビルドプラグインの除外設定など）は、そのプロジェクトの `CLAUDE.md` に置く
