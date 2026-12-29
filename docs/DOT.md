# DOT — Anubis-MCP ワーカー指示（canonical）

> TAS 共通リポ運用標準（`repository-standard-rollout`）が要求する canonical な worker guidance。
> 目的・保護条件の正本は [PURPOSE.md](../PURPOSE.md)。実行規約は [LOOP.md](../LOOP.md)、発火と停止は [AUTOMATION.md](../AUTOMATION.md)、入口は [AGENTS.md](../AGENTS.md)。
> 兼任ワーカー「Dot」の自己ループ指示（報告形式・待ち・終了条件）は [DOT.md](../DOT.md) にあり、既存参照のために残す。本ファイルと矛盾する場合は、本ファイルが作業範囲・検証・公開経路の正本。

## 作業範囲

- 現在の着手項目は [GOAL.md](GOAL.md) の `## Active Goal` と `## Next Action` が示す 1 件だけ。ready な Work の本文（`Status` / `Task` / `Acceptance`）は [MILESTONES.md](MILESTONES.md) の `### Work <ID>`。
- 全体計画は [GOAL_LONG_TERM.md](GOAL_LONG_TERM.md)、短期計画と Plan ID は [ORDER.md](../ORDER.md)。成果ごとの判定手順は [EVAL.md](../EVAL.md)。
- 1 run = 1 改善。別の目的や backlog を探し直さない。入力・権限・他担当成果の不足は、その Work だけを waiting にし、解除条件と証拠を MILESTONES に残す。

## 使えるコマンド

Node.js `>=18.0.0` / npm `>=8.0.0`（`package.json` の `engines`）。実行はリポジトリルート。

| 目的 | コマンド |
|---|---|
| 依存導入（install script を抑える） | `npm ci --ignore-scripts` |
| Prisma client 生成 | `npm run db:generate` |
| テスト（全量・直列） | `npm test -- --runInBand` |
| テスト（対象ファイルのみ） | `npm test -- --runInBand --runTestsByPath domains/workflow-rules/services/<name>.spec.ts` |
| lint | `npm run lint`（`eslint --fix` のため対象を絞る） |
| build | `npm run build` |
| commit guard の検査 | `python3 tools/commit_guard.py` |

`npm test` の探索範囲は `src/` 配下の `*.spec.ts`（`package.json` の Jest 設定）。`test/` 配下は `npm test` の範囲外。

## 検証

- 受入条件は MILESTONES の `Acceptance` 行と EVAL.md §1 が正本。exit code だけでなく出力を読み、passed/failed 件数を確認する。
- 証拠（コマンドと出力の要点）を MILESTONES の `Evidence` に残したときだけ状態を移行する。証拠がなければ `未確認`。
- 文書のみの変更では製品テストを再実行しない。同じ入力・環境の成功済み検証は再利用する。

## 安全境界

- 既存 MCP tool 名・入力互換性、Prisma schema/migration と利用者 DB を保全する。破壊的 DB 操作、秘密の読み出し、release・deploy・外部送信は別途明示的に許可されない限り行わない。
- default branch へ直接 push しない。force-push・履歴書き換えをしない。`git add -A` / `git add .` で他作業者の in-flight 変更を巻き込まない。
- driver・cron・daemon・台帳・通知経路を新設せず、既存の driver / LOOP / control plane を置き換えない。

## handoff

1. 変更ファイルだけを `git add <path>` し、Conventional Commits で commit する。commit 時に `COMMIT_GUARD.json` の静的ルール（`tools/commit_guard.py`）が index を検査する。
2. 設定済みの TAS 公開経路で非draft PR を作り、既存の TAS merge scope へ渡す。merge は着地担当が行う。
3. 作業側の完了 = 検証緑 **かつ** 非draft PR が merge scope に入った状態。local commit だけ、clean worktree だけ、未公開の default branch commit は完了ではない。
4. 変更不要なら形式的な commit を作らず、根拠（確認した箇所と理由）を報告する。
