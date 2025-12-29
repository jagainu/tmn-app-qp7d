# tmn-calendar-240704

> **Status**: 🎨 DESIGNING

## 概要

シンプルで使いやすいカレンダーアプリ。イベントの追加、表示、編集、削除が可能です。

## 機能

- [ ] イベント追加
- [ ] イベント編集
- [ ] イベント削除
- [ ] 月表示
- [ ] 週表示
- [ ] 日表示
- [ ] イベント色分け

## 画面

| パス | 画面名 | 説明 |
|------|--------|------|
| `/` | カレンダーページ | メインのカレンダービュー（月/週/日）を表示 |
| `/event/new` | イベント作成ページ | 新規イベントを追加するページ |
| `/event/[id]/edit` | イベント編集ページ | 既存のイベントを編集するページ |

## データ

### Event

| フィールド | 型 | 説明 |
|-----------|-----|------|
| id | string | イベントの一意の識別子 |
| title | string | イベントのタイトル |
| description | string | イベントの詳細説明 |
| startDate | date | イベント開始日 |
| endDate | date | イベント終了日 |
| color | string | イベントの色 |

## 認証

なし

---

## Tech Stack

- Framework: Next.js 14 (App Router)
- Styling: Tailwind CSS + shadcn/ui
- Database: Vercel KV
- Hosting: Vercel
