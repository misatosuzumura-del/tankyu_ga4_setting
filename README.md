# tankyu_ga4_setting

tankyu.baton8.com（探究Knock）の Google Search Console / GA4 設定・インデックス管理リポジトリ

## サイト情報

| 項目 | 内容 |
|------|------|
| URL | https://tankyu.baton8.com/ |
| サービス名 | 探究Knock |
| 概要 | 教員向け無償教材ポータルサイト |
| 運営 | 株式会社baton |

## Search Console 設定状況

| 項目 | 状態 | 備考 |
|------|:----:|------|
| プロパティ登録 | ✅ | 2026/03/04 登録 |
| 所有権確認 | ✅ | 委任済み |
| robots.txt | ✅ | 2026/03/09 取得済み（69バイト） |
| sitemap.xml | ✅ | 2026/03/10 正常処理済み（15ページ検出） |

## インデックス状況（2026/03/10 確認）

### インデックス登録済み ✅

| URL | 状態 |
|-----|:----:|
| `https://tankyu.baton8.com/` | ✅ Google に登録済み |
| `https://tankyu.baton8.com/list` | ✅ Google に登録済み |

### 未登録（対応不要）

| 理由 | ページ数 | 該当URL | 備考 |
|------|:-------:|---------|------|
| ページにリダイレクトがあります | 3 | `/login`, `/register`, `/reset` | ログイン系ページ。JSクライアントサイドリダイレクト。検索不要 |
| クロール済み - インデックス未登録 | 2 | `/user` 他 | ログイン必須ページ。検索不要 |
| 見つかりませんでした（404） | 1 | `/material/26/apply` | サイト内リンクから発見されたが実体なし |

> これらのエラーは検索に出す必要のないページに関するものなので、**対応不要**です。

## sitemap.xml 内容（15ページ）

| URL | priority | 検索に出すべきか |
|-----|:--------:|:--------------:|
| `/` | 1.0 | ✅ |
| `/login` | 0.8 | ❌ |
| `/list` | 0.8 | ✅ |
| `/terms` | 0.8 | △ |
| `/register` | 0.8 | ❌ |
| `/reset` | 0.8 | ❌ |
| `/user` | 0.8 | ❌ |
| `/material/21` | 0.7 | ✅ |
| `/material/22` | 0.7 | ✅ |
| `/material/23` | 0.7 | ✅ |
| `/material/24` | 0.7 | ✅ |
| `/material/25` | 0.7 | ✅ |
| `/material/26` | 0.7 | ✅ |
| `/material/27` | 0.7 | ✅ |
| `/material/28` | 0.7 | ✅ |

## robots.txt 内容

```
User-agent: *
Allow: /
Sitemap: https://tankyu.baton8.com/sitemap.xml
```

## Search Console ユーザー

大鹿春花, 川嶋悠里, 根本茉, 田村正資, 穂浪円佳, 鈴村美里

## 改善提案（将来対応）

- [ ] sitemap.xml から `/login`, `/register`, `/reset`, `/user` を除外
- [ ] ログイン系ページに `<meta name="robots" content="noindex">` 追加
- [ ] `/material/*/apply` のURL処理（適切な404レスポンス or noindex）
- [ ] 教材ページの動的 sitemap 自動更新（API連携）
- [ ] 各ページに lastmod を設定

## ディレクトリ構成

```
.
├── README.md           # 本ファイル（設定状況・インデックス管理）
├── docs/
│   ├── site-content.md      # サイトコンテンツのマークダウン
│   └── lp-content.md        # LPコンテンツのマークダウン
└── reports/
    └── 2026-03-10_index-check.md  # インデックス確認レポート
```
