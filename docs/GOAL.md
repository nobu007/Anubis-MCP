# GOAL

## 正本への参照

- 長期計画は [ORDER.md](../ORDER.md)。
- 状態と証拠は [MILESTONES.md](MILESTONES.md)。判定手順は [EVAL.md](../EVAL.md)。

## Active Goal

MS-002 の最初の増分として、ステップ進捗の取得1経路を既存リポジトリへ移し、既存の MCP 応答を保つ。完了条件は対象経路の互換性テストと単体テストのベースラインを通すこと。期限は着手から1回の bounded run（30分目安）。

## Next Action

`step-query.service.ts` のステップ進捗取得と既存 `step-progress.repository` の返り値・失敗条件を照合し、最小の移行箇所を選ぶ。
