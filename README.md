# claude-plugins

tatsukinara0411-spec の個人用 Claude Code プラグイン置き場（マーケットプレイス）です。

## 導入方法

Claude Code で以下を実行します。

```
/plugin marketplace add tatsukinara0411-spec/claude-plugins
/plugin install video-tools@tatsukinara-plugins
```

導入すると、**どのリポジトリのセッションでも**プラグインのスキルが使えるようになります。

## 収録プラグイン

### video-tools
共有された動画（主にYouTube）のリンク／文字起こしを端的に要約し、実務で使えるポイントを抽出します。

- スキル: `video-summary`
- 使い方: 動画のリンクか文字起こしを貼って「まとめて」「要約して」と言う

## 構成

```
claude-plugins/
├── .claude-plugin/
│   └── marketplace.json       # マーケットプレイスの目録
└── video-tools/               # プラグイン
    ├── .claude-plugin/
    │   └── plugin.json         # プラグイン情報
    └── skills/
        └── video-summary/
            └── SKILL.md         # スキル本体
```
