# claude-memory-pruner

A Claude Code skill that audits and prunes the `auto-memory` system.

## What it does

Claude Code's `auto-memory` grows over time — user preferences, project context, feedback rules, reference pointers all accumulate in per-project memory files. Without periodic maintenance:

- `MEMORY.md` approaches the 200-line front-load cap and newer entries get truncated
- Stale facts linger and mislead future sessions
- Duplicate content drifts out of sync
- Orphan files pile up after renames and reshuffles

`memory-pruner` walks the memory tree, detects these issues, and produces a report. Every destructive action requires your approval — the skill never auto-deletes.

## Install

### Claude Code / Claude Desktop (single-user)

```bash
mkdir -p ~/.claude/skills/memory-pruner
curl -fsSL https://raw.githubusercontent.com/zawatton/claude-memory-pruner/main/SKILL.md \
  -o ~/.claude/skills/memory-pruner/SKILL.md
```

Restart Claude Code (or reload skills).

### From SkillHub.club

Copy `SKILL.md` from [skillhub.club](https://skillhub.club) and paste into `~/.claude/skills/memory-pruner/SKILL.md`.

### Project-scoped install

Drop `SKILL.md` into `<your-repo>/.claude/skills/memory-pruner/SKILL.md` to make the skill available only for that project.

## Usage

Just ask Claude to audit memory. Any of these trigger the skill:

- "Audit my memory"
- "Prune stale memory"
- "Clean up MEMORY.md"
- 「メモリを整理して」
- 「古い記憶を消して」

Claude will:

1. Read `MEMORY.md` and every memory file in your current project.
2. Classify findings into **orphans / broken links / duplicates / stale / bloat**.
3. Show you the report.
4. Wait for your approval on each recommended action.
5. Apply the approved changes and summarize.

## What gets detected

| Category | Example |
|---|---|
| Orphan | `project_old_feature.md` sits in the directory but `MEMORY.md` doesn't reference it |
| Broken link | `MEMORY.md` points to `feedback_xxx.md` but the file is gone |
| Duplicate | Two memories both document "prefer pnpm over npm" |
| Stale | `project` memory says "rolling out next month" and that month was 4 months ago |
| Bloat | `MEMORY.md` is at 210 lines — past the front-load cap |

## Design principles

- **Report, don't surprise.** Every destructive step requires a yes.
- **Keep the index scannable.** 200-line cap isn't soft — past that, Claude doesn't see the extra entries.
- **Individual files stay focused.** 50 lines is a healthy ceiling; split instead of padding.
- **Memory isn't a log.** Code patterns, git history, fix recipes, or anything derivable from the current repo shouldn't be here.

## Contributing

Issues and PRs welcome. The skill itself is a single `SKILL.md` — small enough that most improvements are a prompt tweak.

## License

MIT — see [LICENSE](LICENSE).

## Related

- [Claude Code memory docs](https://docs.claude.com/en/docs/claude-code/memory) — the official memory system this skill works against.
- [SkillHub.club](https://skillhub.club) — community skill index.
- [zawatton/anvil.el](https://github.com/zawatton/anvil.el) — Emacs-side MCP server by the same author; complements skill workflows with Elisp-native tools.

## 日本語

Claude Code の `auto-memory` システムを定期的に監査・整理するスキルです。

孤児ファイル・壊れたリンク・重複・陳腐化・肥大化を検出してレポートし、ユーザー承認の上でのみファイルを修正・削除します。
毎ターン読み込まれる `MEMORY.md` を 200 行以内に保ち、個別メモリファイルを焦点のはっきりしたサイズに収めることが目的です。

トリガー例: 「メモリを整理して」「プルーニングして」「古い記憶を消して」など。
