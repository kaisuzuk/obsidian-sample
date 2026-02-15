# 🏠 Home

> Vault を開いたらまずここ。

## 📋 タスク
- TaskNotes のビューを開く → `Ctrl/Cmd + P` → `TaskNotes: Open tasks view`
- カンバンボード → `TaskNotes: Open kanban board`
- カレンダー → `TaskNotes: Open calendar view`

## 📥 Inbox（Teams連携）
### 最近の会議メモ
```dataview
LIST
FROM "Inbox/Meetings"
SORT file.ctime DESC
LIMIT 5
```

### 最近のチャット要約
```dataview
LIST
FROM "Inbox/Chats"
SORT file.ctime DESC
LIMIT 5
```

## 🚀 進行中プロジェクト
```dataview
TABLE status
FROM "Projects"
WHERE status = "active"
SORT file.name ASC
```

## 📝 最近の技術メモ
```dataview
LIST
FROM "Tech" AND !#MOC
SORT file.ctime DESC
LIMIT 10
```

## 📅 最近のデイリーノート
```dataview
LIST
FROM "Daily"
SORT file.name DESC
LIMIT 5
```

## 🗺️ MOC 一覧
```dataview
LIST
FROM "Tech"
WHERE contains(file.name, "MOC")
SORT file.name ASC
```

## 🔗 クイックリンク
- [[Vault Rules]]
