# K-1ENTERPRISE コーポレートサイト

## ディレクトリ構成

```
/
├── index.html        # メインHTML（全セクション）
├── logo.png          # ヘッダー・フッター共通ロゴ
├── README.md         # 本ファイル
└── img/              # 画像ディレクトリ
    ├── hero.jpg                # ヒーローセクション背景
    ├── recruit-main.jpg        # Recruit メイン画像
    ├── recruit-mid.jpg         # Mid Career サムネイル
    ├── recruit-new.jpg         # New Graduates サムネイル
    ├── recruit-interview.jpg   # Interview サムネイル
    ├── company.jpg             # Company セクション画像
    ├── service.jpg             # Service セクション画像
    ├── social.jpg              # Social Contributions 背景
    ├── blog1.jpg               # Blog 記事1 サムネイル
    ├── blog2.jpg               # Blog 記事2 サムネイル
    ├── blog3.jpg               # Blog 記事3 サムネイル
    ├── pickup1.jpg             # Pickup 記事1 サムネイル
    ├── pickup2.jpg             # Pickup 記事2 サムネイル
    ├── pickup3.jpg             # Pickup 記事3 サムネイル
    ├── office1.jpg             # Office メイン画像（左・大）
    ├── office2.jpg             # Office サブ画像（右上）
    └── office3.jpg             # Office サブ画像（右下）
```

---

## 画像の差し替え方法

`img/` フォルダ内のプレースホルダー画像を、**同じファイル名**で実際の写真に上書きするだけで反映されます。

| ファイル名 | 推奨サイズ | 用途 |
|---|---|---|
| `hero.jpg` | 1400 × 700px | ヒーロー背景（全幅） |
| `recruit-main.jpg` | 600 × 450px | Recruit メイン |
| `recruit-mid.jpg` | 400 × 300px | Mid Career |
| `recruit-new.jpg` | 400 × 300px | New Graduates |
| `recruit-interview.jpg` | 400 × 300px | Interview |
| `company.jpg` | 600 × 400px | Company |
| `service.jpg` | 600 × 400px | Service |
| `social.jpg` | 1200 × 400px | Social Contributions 背景 |
| `blog1.jpg` 〜 `blog3.jpg` | 400 × 300px | Blog サムネイル |
| `pickup1.jpg` 〜 `pickup3.jpg` | 400 × 300px | Pickup サムネイル |
| `office1.jpg` | 800 × 600px | Office 左・大 |
| `office2.jpg` 〜 `office3.jpg` | 600 × 400px | Office 右・上下 |

> **ポイント:** 画像はすべて CSS の `object-fit: cover` でトリミング表示されるため、多少サイズが異なっていても問題ありません。

---

## ページ構成（セクション順）

1. **Header** — ロゴ・グローバルナビ・メニューボタン（固定）
2. **Hero** — キャッチコピー・サブコピー・背景画像
3. **Quick Links** — Recruit / Company / Service への導線カード
4. **Recruit** — 採用情報・メイン画像・3カテゴリカード
5. **Company / Service** — 2カラム情報カード
6. **Social Contributions** — 社会貢献活動バナー
7. **Blog / Pickup** — 各3件のカードグリッド（2カラム）
8. **Office** — オフィス紹介（左1枚 ＋ 右2枚）
9. **Contact Us** — お問い合わせバナー
10. **Footer** — リンク・SNS・著作権

---

## レスポンシブ対応

| ブレークポイント | レイアウト |
|---|---|
| 1025px 以上 | フルデスクトップ（余白 56px） |
| 1024px 以下 | タブレット（余白 32px） |
| 900px 以下 | スマートフォン（余白 20px）・1カラム化 |
| 480px 以下 | 小型スマートフォン対応 |

SP（900px 以下）での主な変更点：
- ヘッダーナビ非表示（ハンバーガーメニューボタンのみ表示）
- Quick Links・各セクションが1カラムに切り替わり
- SP画像はすべて `aspect-ratio: 4/3` 固定

---

## 技術仕様

- **HTML5** / **CSS3**（外部ライブラリ・フレームワーク不使用）
- **Google Fonts**: Noto Sans JP（本文）/ Montserrat（見出し）
- **JavaScript**: 最小限（現時点ではハンバーガーメニューの動作は未実装）
- すべての色・余白・シャドウは CSS カスタムプロパティ（`--変数名`）で管理

---

## 今後の実装予定・カスタマイズ箇所

- [ ] ハンバーガーメニューの開閉アクション（SP用）
- [ ] 各 `href="#"` を実際のページURLに変更
- [ ] お問い合わせページ（`Contact`）の実装
- [ ] ブログ・ピックアップ記事をCMS連携またはページ化
- [ ] Google Analytics / タグマネージャーの埋め込み
- [ ] OGP・meta description の設定

---

## 連絡先

〒150-0001 東京都渋谷区神宮前1-2-3  
TEL. 03-1234-5678
