# Run State: {{issue-id}}

> `/run-feature-workflow` が止まるたびに上書きする、この Run の「いまどこにいて、何を待っているか」。
> 置き場: `.dev-agent-team/runs/{{issue-id}}/state.md`（Phase 単位レイアウトなら `.dev-agent-team/logs/state-{{issue-id}}.md`）。Git 管理しない。
> 書き方・読み方の正は `workflows/feature-development.md` §3.4。

## 状態

- **status**: {{実行中 / 人間待ち / ブロック / 完了}}
- **更新**: {{YYYY-MM-DD HH:MM}}
- **作業ブランチ**: {{branch-name}}（最後のコミット: {{short-sha}}）
- **PR**: {{PR URL / 未作成}}
- **現在の Phase**: {{Phase N: 名前}}（再開時はここから: `/run-feature-workflow --resume {{issue-id}}`）

## 待っているもの（人間待ち / ブロックのとき）

番号は会話・成果物と揃える。回答をここに書き込んでから再開してもよい。

| # | 待っているもの | 区分 | 回答 |
|---|---|---|---|
| {{1}} | {{例: 受け入れ基準 3 件の承認}} | {{〔事前承認〕/ Stop Condition / セーフガード / 質問}} | {{空欄 = 未回答}} |

## ここまでに AI が決めたこと（§3.2 の委任判断）

人間が覆す場合はこの番号で指す。覆した判断は Phase 8 で Decision Log の候補になる。

| # | 判断 | 理由 | 記録先 |
|---|---|---|---|
| {{D1}} | {{例: 実装案 A を採用}} | {{例: 既存の filter 系パターンに揃う}} | {{implementation-plan.md}} |

## 再開時に最初に確かめること

- {{例: 作業ブランチがリモートと一致しているか（`git fetch` / `git status`）}}
- {{例: 待っている間に main に入った変更が、今回の影響範囲に触れていないか}}
