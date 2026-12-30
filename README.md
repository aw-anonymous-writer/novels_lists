# novels_lists

匿名の作家さんの全作品情報を集約するリポジトリです。
検索ページはここから動的に読み取ります。

## ステータス（status）

`_meta.json` の `status` フィールドで以下の3つに分けています。

| status | 意味 |
|--------|------|
| `構想中` | 企画・プロット段階。まだ連載開始していない作品 |
| `連載中` | カクヨム等で連載中の作品 |
| `完結` | 完結済みの作品 |

（既存作品の「完結済み」表記は `完結` に統一）

## フォルダ構造

```
AWN-0001/
  A/
    _meta.json          ← 基本メタ（必須。検索・表示用）
    links.json          ← URL集（カクヨム、特設、その他）
    banner.json         ← バナー設定（任意。オーバーレイ強度など）
    overview.md
    introduction.md
    characters.md
    world.md
    skills.md
    Banner.jpg | Banner.png | Banner.gif   ← カバー画像（いずれか）
    ...
  B/
    ...
```

### 主要ファイル
- `_meta.json` : id, title, shortTitle, genre, status, synopsis, tags, order, featured, contest など
- `links.json` : kakuyomu, specialSite, other urls
- `banner.json` : overlayOpacity (0-1), objectPosition など
- Banner.* : 自動でカバー表示。マウス追従パララックス対応

ファイルは必要なものだけ置くでOKです。

## 作品一覧（2026-12-30時点）

### 連載中
- AWN-0001-A 世界最難関のダンジョンが、なぜかてくてくついてくる
- AWN-0002-A 無色の魔術師
- AWN-0003-A 糸紡ぎのリゼッタ、世界を織る

### 完結
- AWN-0004-A 帰り道の影踏み勇者

### 構想中
- AWN-0005-A 瞬間コレクター
- AWN-0006-A 王立大魔導院のダウナー事務室長
- AWN-0007-A 初詣
- AWN-ED-001-A 異世界法廷の無敗弁護人
- AWN-ED-002-A 世界はすべてコードで織られている
