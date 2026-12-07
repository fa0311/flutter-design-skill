# flutter-design-skill

エージェント AI に高品質な Flutter / Dart を書かせるための設計思想 skill。
[Agent Skills](https://agentskills.io) 形式の `SKILL.md` 1 枚で、Claude Code / Codex / Gemini CLI / Cursor / Copilot 等で共通に使える。

- 正本: `skills/flutter-design/SKILL.md`

## ユーザーレベルで導入する

```sh
npx skills add fa0311/flutter-design-skill -g -y
```

[skills CLI](https://github.com/vercel-labs/skills) が `~/.agents/skills/flutter-design` に置き、各エージェントのディレクトリへリンクする。手動なら:

```sh
# このリポジトリを clone した直下で
mkdir -p ~/.agents/skills ~/.claude/skills
ln -s "$PWD/skills/flutter-design" ~/.agents/skills/flutter-design
ln -s "$PWD/skills/flutter-design" ~/.claude/skills/flutter-design
```

`~/.agents/skills` はベンダ中立の探索パスで、Claude Code 以外の主要エージェントはここを読む。
Windows は `mklink /D` で張る。

## 検証

```sh
npx skills-ref validate ./skills/flutter-design
```
