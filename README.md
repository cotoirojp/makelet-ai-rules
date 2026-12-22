# makelet-ai-rules

[makelet](https://makelet.dev) で公開するアプリを AI で作るときのルールを、スキル（SKILL.md）にしたものです。

このリポジトリの中身は、makelet の本番のデプロイのたびに自動で書き出しています。直接は直さないでください。

## Claude Code で入れる

```
/plugin marketplace add cotoirojp/makelet-ai-rules
/plugin install makelet@makelet-ai-rules
```

`/plugin` の画面で、このマーケットプレイスの自動更新をオンにすると、ルールを直したときにスキルも新しくなります。

| プラグイン | 使える機能 |
|---|---|
| `makelet-basic` | データとファイルの保存だけの版 |
| `makelet-fetch` | APIキーの呼び出しも使える版 |
| `makelet` | APIキーの呼び出しと会員ログインも使える版。サーバー側の worker.js は、スタンダードプランと招待プランだけ |

どの版を入れるかは、makelet のアプリの管理画面の「コマンドで入れる」の欄に出ます。

## そのほかのツール

`plugins/<プラグイン>/skills/makelet` のフォルダを、使うツールのスキルの置き場所に置いてください（Claude Code は `~/.claude/skills/`、Codex・Gemini CLI などは `~/.agents/skills/`）。Zip は https://makelet.dev/ai-rules/v1/full/makelet-skill.zip などからも取れます。
