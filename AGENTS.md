# AGENTS.md — Anubis-MCP

> このファイルは **tas-autopilot** が kind=`product`（product）向けに自動生成した**運用規約の種**です。
> 憲法・存在意義（`SYSTEM_CONSTITUTION.md` / `PURPOSE.md`）の**下位**。矛盾時は上位が優先され、本ファイルが修正されます。
> 生成後は自由に編集してください（**再生成は行われません** — AGENTS.md が存在すれば上書きしません）。
> 生成元: `tas_autopilot/templates/agents_md/product.md.j2`

優先順位: `SYSTEM_CONSTITUTION.md` > `PURPOSE.md` > `adr/ADR-*.md` > `AGENTS.md`。

---

## §0 計画と評価の参照（作業開始・再開・成果受入時）

- 作業の**開始・再開・成果受入・段階移行**の前に、全体計画 [`docs/GOAL_LONG_TERM.md`](docs/GOAL_LONG_TERM.md)、短期計画 [`ORDER.md`](ORDER.md) と評価指示 [`EVAL.md`](EVAL.md) を読み、該当項目（`docs/MILESTONES.md` の Acceptance 行）と**現物の証拠**（コマンド出力・件数・exit code）を照合する。
- 判定は `EVAL.md` §1 の合格／不合格／未確認に従い、証拠がない場合は**未確認**として記録する（未計測と実測ゼロを区別し、証拠のない合格・段階移行を主張しない）。
- 計画・受入条件・検証入口に実質的な変更が出た場合は、`docs/GOAL_LONG_TERM.md` / `ORDER.md` / `EVAL.md` / `docs/MILESTONES.md` / `REPO_METADATA.json` を同一変更で更新する。
- 自律 run の実行規約・権限は `LOOP.md` が担う（本節は参照の追加であり、権限・予算・driver 管理面を変更しない）。

## §0.5 共通運用標準とワーカー指示（作業開始時）

- 共通運用の仕組みへの接続: 共有のリポ運用標準は tas-repository-standard の `registry/standards.yaml`（カタログ正本）を参照する。共有標準の適用・保守は `repository-standard-maintenance` スキルの手順に従い、共有ルールを本リポジトリへコピーしない。
- ワーカー指示の正本（コマンド・検証・安全境界・handoff）は [docs/DOT.md](docs/DOT.md)。Dot 役の自己ループ指示は [DOT.md](DOT.md)。
- commit 時の静的検査は `COMMIT_GUARD.json` と `tools/commit_guard.py` が担う（ルールは宣言のみ、コマンド実行なし）。

## §1 最優先ルール —— 着手した作業は検証後に TAS 標準の公開経路（PR）まで届ける

作業ツリーと index は**共有資源**です。バックグラウンドの driver / make-run / subagent が**同時に commit し得る**前提で動きます。

1. **即 commit**。verify-done したら同ターンで commit。「path 指示を待つ」＝「放棄」。
2. **path 隔離 add**。`git add <自作業ファイル>` のみ。`git add -A` / `git add .` は**禁止**（他エージェントの in-flight 作業を巻き込む）。
3. **同ターンで公開経路へ渡す**。commit → 設定済み TAS 経路で非draft PR 作成まで1ターンで完結。default branch へ直接 push しない。
4. **「完了」の定義** = 検証緑 **かつ** 非draft PR が既存の TAS merge scope に入った状態。local commit だけ、clean worktree だけ、未公開の default branch commit は完了ではない。

### sweep（`make-run`）の実態 —— 未 commit 放置は吸収される

バックグラウンドの `make-run` が未 commit 残差を定期的に一括回収します（例: `chore(make-run): commit N remaining change(s)`）。汎用 catch-all メッセージで**自作業と無関係のファイルも混載**され得ます。未 commit 放置 → 巻き込まれ → driver が上に commit を積む → 履歴書換不可、を防ぐため、**自分が手を入れたものは例外なく即 commit して公開経路（PR）まで**。

---

## §2 フルオート同時開発環境の実態と協調

- **driver**: `goaldev` がゴールを選択・駆動し、`docs/GOAL.md` を更新します。
- **sweep**: `make-run` が未 commit 残差を回収（§1）。
- **subagent**: 個別 feature を担う実装エージェントが `subagent-<Role>-*` ブランチで稼働します。

### 協調エチケット

- 開始・再開・完了時は [docs/GOAL.md](docs/GOAL.md)、[状態の正本](docs/MILESTONES.md)、[EVAL.md](EVAL.md) を照合し、次の一手を現時点の証拠で判断する。依存待ちは状態の正本に残し、driver に渡す目的には実際に受け入れる成果を書く。
- **driver の live 管理ドキュメントを直接編集しない**（`docs/GOAL.md` / `docs/GOAL_PLAN.md` / `docs/MEMO.txt` は driver がサイクル中に書き換えます）。意思表示は signal 経由。
- **mid-edit 変更の再検出**。編集中にファイルが他エージェントに変更されたら、commit 直前に `git diff` / `git status` で検出。Edit が "file modified mid-edit" で失敗したら**再 Read してから再適用**（古い内容で上書きしない）。
- **役割分担**。並行 dev エージェントが個別 feature 実装を担い、あなたは全体計画・アーキテクチャ・横断修正・文書を担います。**自分が手を入れたものは例外なく main まで**。
- **driver 稼働ブランチから `checkout` で退避しない**。退避が必要なら `git worktree` で隔離。

---

## §3 検証ゲート

CI の有無・実コマンドは `README.md` / `Makefile` で確認してください（リポ固有）。標準的なゲート:

```bash
make test          # テスト本体（リポの実コマンドを README で確認）
make lint          # 静的解析（実コマンドを確認）
```

### 検証規律

- **e2e と lint/test は並行しない**（ブラウザ/プロセスが CPU 枯渇し timeout flake）。順次・分離。
- **全量回帰は serial**（`--workers=1` 相当）。
- **exit code を信じない**。"completed (exit code 0)" が実出力と乖離することがあります。**出力を必ず読み**、passed/failed 件数を確認。
- **fresh HEAD で再検証**。final review は commit 時の「緑」主張を現 invocation で独立再実行して裏取る。

---

## §4 runtime vs seed（何を commit するか）

`.gitignore` が runtime artifact を commit 対象から除外します。原則: **生成された構造情報・ソース・seed 設定は commit、実行ごとに変わる runtime 出力は commit しない**。詳細は `.gitignore` の tas-autopilot repo-standard 管理ブロックを参照（repo-standard 機能が維持）。

---

## §5 commit 規約

**Conventional Commits + scope**。実測の scope は `git log --oneline -20` で確認してください。1 commit = 1 關心事。

---

## §6 既知の落とし穴（リポ固有・追記せよ）

- この節は**空欄の種**です。リポジトリで実際に踏んだ gotcha（環境・依存・実行時の罠）を追記してください。
- `git add -A` 禁止（§1）。runtime artifact や他エージェントの in-flight を巻き込む。
- driver 管理ファイルを直接編集しない（§2）。

---

## §7 報告

- **日本語で**報告する。
- 完了基準を明示: 「何を変更したか・検証結果（件数）・`main` 反映状況・残課題」。
- 「実装したが未 commit」「push していない」は**未完了**として報告しない（§1）。
