---
created: "{{date:YYYY-MM-DD}}"
project: "[[]]"
project_prefix: ""
tags:
---

# 課題一覧

> 1課題1ノートで管理。このノートは Dataview による自動一覧。
> 課題ノートのテンプレートは `Issue Note` を使う。
> チーム共有版（Excel等）からの転記は [[M365 Copilot 転記プロンプト集]] を参照。

📎 共有版: [課題管理表.xlsx](リンク)

## 課題の作り方

1. `Issues/` フォルダに新規ノートを作成
2. テンプレート `Issue Note` を適用
3. ファイル名: `{プロジェクト略称}-{連番} {課題名}` （例: `JMS-001 在庫引当タイミングの確定`）
4. フロントマターの `issue_id`, `project`, `status` 等を入力

## オープン課題

```dataview
TABLE
  issue_id AS "ID",
  status AS "状態",
  assignee AS "担当",
  due AS "期限",
  created AS "起票日"
FROM "Projects"
WHERE project = this.project AND status != "完了" AND issue_id
SORT due ASC
```

## クローズ課題

```dataview
TABLE
  issue_id AS "ID",
  assignee AS "担当",
  due AS "期限"
FROM "Projects"
WHERE project = this.project AND status = "完了" AND issue_id
SORT due DESC
```

## 状態の凡例
- `未着手` — まだ対応開始していない
- `対応中` — 作業中
- `回答待ち` — 外部への確認待ち
- `完了` — 解決済み（結論を課題ノートに記載）

