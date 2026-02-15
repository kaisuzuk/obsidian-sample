# 🔧 Power Automate セットアップガイド

> Teams の会議議事録・チャット要約を自動的に Obsidian Vault に蓄積するための設定手順。

## 前提条件

- Microsoft 365 ライセンス（Business Basic 以上）
- Power Automate へのアクセス権
- OneDrive for Business
- Obsidian Vault が OneDrive 上 or OneDrive と同期するフォルダにあること

## Vault の同期方法

Obsidian Vault を OneDrive と同期させる方法は2つ：

### 方法1：Vault を OneDrive 上に直接置く（推奨）
Vault フォルダを OneDrive 内に配置すれば、Power Automate が直接ファイルを書き込める。

### 方法2：ローカル Vault + rsync / シンボリックリンク
ローカルの `Inbox/` フォルダだけ OneDrive にシンボリックリンクを張る。

```bash
# 例：Inbox だけ OneDrive と連携
ln -s ~/OneDrive/ObsidianInbox ~/path-to-vault/Inbox
```

---

## フロー1：会議議事録の自動保存

### 概要
Teams 会議が終了するたびに、トランスクリプト（文字起こし）を取得し、Markdown ファイルとして保存する。

### Power Automate 設定手順

1. https://make.powerautomate.com にアクセス
2. 「+ 作成」→「自動化されたクラウドフロー」

#### トリガー
- **When a new Teams meeting recording is available**
  - または「スケジュール」で定期実行（1日1回）

#### アクション構成

```
[トリガー] Teams 会議の録画/トランスクリプトが利用可能
    ↓
[アクション] Microsoft Graph - 会議トランスクリプトを取得
    HTTP リクエスト:
    GET https://graph.microsoft.com/v1.0/me/onlineMeetings/{meetingId}/transcripts
    ↓
[アクション] (オプション) AI Builder - テキスト要約
    または M365 Copilot コネクタで要約を生成
    ↓
[アクション] 変数の初期化 - Markdown テンプレート作成
    値:
    ---
    date: "@{formatDateTime(utcNow(), 'yyyy-MM-dd')}"
    meeting_title: "@{triggerOutputs()?['body/subject']}"
    attendees: []
    source: "Teams"
    tags:
      - type/meeting
    ---

    # @{triggerOutputs()?['body/subject']}

    ## 会議情報
    - **日時**: @{formatDateTime(utcNow(), 'yyyy-MM-dd HH:mm')}
    - **参加者**: @{join(triggerOutputs()?['body/attendees'], ', ')}

    ## 要約（Copilot）
    @{outputs('AI_Summary')?['body/text']}

    ## トランスクリプト（全文）
    <details>
    <summary>クリックで展開</summary>

    @{outputs('Get_Transcript')?['body/content']}

    </details>
    ↓
[アクション] OneDrive - ファイルの作成
    フォルダパス: /ObsidianVault/Inbox/Meetings/
    ファイル名: @{triggerOutputs()?['body/subject']} - @{formatDateTime(utcNow(), 'yyyy-MM-dd')}.md
    コンテンツ: (上記の変数)
```

---

## フロー2：チャット日次要約

### 概要
毎日夕方、その日の Teams チャットメッセージを取得し、要約して Markdown ファイルとして保存する。

### Power Automate 設定手順

1. 「+ 作成」→「スケジュール済みクラウドフロー」

#### トリガー
- **繰り返し**: 毎日 18:00

#### アクション構成

```
[トリガー] 毎日 18:00
    ↓
[アクション] Microsoft Graph - チャットメッセージを取得
    HTTP リクエスト:
    GET https://graph.microsoft.com/v1.0/me/chats?$expand=messages($filter=createdDateTime ge {today})
    ↓
[アクション] Apply to each - 各チャットのメッセージを整形
    ↓
[アクション] (オプション) AI Builder - テキスト要約
    ↓
[アクション] OneDrive - ファイルの作成
    フォルダパス: /ObsidianVault/Inbox/Chats/
    ファイル名: Teams チャット要約 - @{formatDateTime(utcNow(), 'yyyy-MM-dd')}.md
    コンテンツ: Markdownテンプレートに沿った内容
```

---

## 簡易代替案：M365 Copilot 手動コピー

Power Automate のセットアップが難しい場合の代替手段：

### 毎日の手順（2分で完了）

1. **Teams で M365 Copilot を開く**
2. 以下のプロンプトを実行：

```
今日の全てのチャットでの重要なやり取りを、以下の形式で要約してください：

## 重要なやり取り
- （相手名）: 要点

## 発生したアクション
- [ ] アクション内容（期限があれば記載）
```

3. **出力をコピー**
4. **Obsidian で `Inbox/Chats/` に新規ノートを作成**（Chat Summary テンプレート使用）
5. **貼り付け**

### 会議後の手順（1分で完了）

1. **Teams の会議チャットで Copilot に「議事録を要約して」と依頼**
2. **出力をコピー**
3. **Obsidian で `Inbox/Meetings/` に新規ノート作成**（Meeting Note テンプレート使用）
4. **貼り付け → 決定事項・アクションアイテムを整理**

---

## M365 Copilot おすすめプロンプト集

### 会議要約
```
この会議の要約を以下の構造で作成してください：
1. 要約（3行以内）
2. 決定事項（箇条書き）
3. アクションアイテム（担当者・期限付き）
4. 未解決の論点
```

### チャット要約（日次）
```
今日の全チャットから以下を抽出してください：
1. 私に関係する重要な情報やリクエスト
2. 私がアクションを求められている項目
3. 共有された技術情報やリンク
```

### チャット要約（プロジェクト別）
```
「{プロジェクト名}」に関する今週のチャットを要約してください。
決定事項、変更点、未解決の課題を分けて記載してください。
```

---

*最終更新: 2026-02-14*
