# novels_lists システム説明

## 管理番号

`AWN-0001-A` 形式。

- AWN: 固定プレフィックス
- 0001: 4桁ゼロ埋め通し番号
- A: サフィックス。A=一次作品。B, C...=同一作品の番外・二次作品など

## info.json スキーマ

```json
{
  "id": "AWN-0001-A",
  "title": "完全なタイトル",
  "short_title": "短い名称",
  "genre": "現代ファンタジー",
  "tags": ["タグー1", "タグー2"],
  "catchphrase": "キャッチコピー",
  "introduction": "紹介文全文",
  "kakuyomu_url": "https://kakuyomu.jp/works/...",
  "status": "連載中",
  "special_site": null
}
```

タグ・紹介文はカクヨムに登録しているものをそのまま使用。

## メインサイトとの連携

メインサイト (aw-anonymous-writer.github.io) がこのリポジトリのデータを参照して検索機能を提供する。
