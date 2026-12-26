# GOAL

## 正本への参照

- 全体計画（長期）は [GOAL_LONG_TERM.md](GOAL_LONG_TERM.md)。
- 短期計画は [ORDER.md](../ORDER.md)。状態と証拠は [MILESTONES.md](MILESTONES.md)。判定手順は [EVAL.md](../EVAL.md)。

## Active Goal

PLAN-002 の最初の増分 WP-001 として、`step-query.service.ts` の `getStepExecutionHistory(stepId)` を既存の `step-progress.repository` 経由へ移し、既存の MCP 応答を保つ。完了条件は WP-001 の Acceptance（回帰 test と `npm test` 緑）を通すこと。期限は着手から1回の bounded run（30分目安）。

## Next Action

Milestone Work: [WP-001](MILESTONES.md#work-wp-001)
