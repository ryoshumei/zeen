---
title: "【検証】Claude Codeはプロンプト途中の「/コマンド」を認識するのか？"
emoji: "🧪"
type: "idea"
topics: ["Claude", "Cursor", "CLI", "Prompt", "SuperClaude"]
published: false
---

Cursorではスラッシュコマンドがハイライトされますが、Claude Codeはターミナル実行のためハイライトされません。では、プロンプトの文中に書いた場合でも/コマンドは動くのか、短く検証しました。

## スクリーンショット

- Cursorでの/コマンドのハイライト
![Cursor のハイライト](./image.png)

- Claude Code（ターミナル）での表示
![Claude Code のターミナル表示](./image%20copy.png)

- 先頭で/入力時のコマンド一覧
![コマンド一覧](./image%20copy%202.png)

## 結論

- 文中に書いた/コマンドも認識・実行された
- ただし末尾の「/new」は実行されないケースがあった

## 検証方法

- 対象プロジェクト: https://github.com/ryoshumei/add-to-calendar
- 対象ファイル: `scripts/supabase-client.js`, `background.js`
- プロンプト例:
  - Look at scripts/supabase-client.js and background.js, then /sc:analyze for security vulnerabilities in the authentication flow then /new
- 出力上で「`/sc:analyze is running…`」が表示され、文中の/コマンド認識を確認
- 一方で最後に置いた`/new`は実行されなかった

## 補足

- `/sc:`系コマンドは `SuperClaude_Framework` に由来（https://github.com/SuperClaude-Org/SuperClaude_Framework）
- `/new` は現在のコンテキストをクリアする内蔵コマンド


