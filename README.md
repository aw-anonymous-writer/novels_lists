# novels_lists

匿名の作家さんの全作品情報を集約するリポジトリです。
検索ページはここから動的に読み取ります。

## フォルダ構造

```
AWN-0001/
  A/
    _meta.json          ← 基本メタ（必須。検索・表示用）
    links.json          ← URL集（カクヨム、特設、その他）
    banner.json         ← バナー設定（任意。オーバーレイ強度など）
    overview.md
    introduction.md
    characters/
      キャラ名.md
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
