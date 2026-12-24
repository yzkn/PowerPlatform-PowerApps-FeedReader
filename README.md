# PowerPlatform-PowerApps-FeedReader

Power Apps で実装した RSS リーダーです。登録したフィードから記事の一覧を取得し、記事の概要を表示します。記事の本文は、ブラウザーの新しいタブで開きます。

![フィード、記事、概要を並べた画面](Images/App01.png)

## 導入

1. [Solutions/WakamikoShinMachi_1_1_0_0.zip](Solutions/WakamikoShinMachi_1_1_0_0.zip) を Power Apps の [ソリューション] でインポートします。
2. アプリ `FeedReader` を開きます。RSS コネクタの接続の許可を求められたら、許可します。
3. 右上の [+] を選択し、フィードの URL を登録します。

RSS コネクタは標準コネクタです。サインインは必要ありません。

## 使い方

| 操作 | 結果 |
| :--- | :--- |
| フィードを選択する | 記事を取得し、一覧に表示する |
| 記事を選択する | 記事の概要を表示する |
| [ブラウザーで開く] を選択する | 記事を新しいタブで開く |
| 右上の更新アイコンを選択する | フィードの一覧を更新し、選択中のフィードの記事を取得し直す |
| 右上の [+] を選択する | フィードを追加する |
| フィードの鉛筆のアイコンを選択する | フィードの URL と表示名を編集する。フィードの削除もこの画面で行う |

- 記事を取得できなかった場合は、メッセージと [再試行] が表示されます。
- 同じ URL のフィードは登録できません。
- 画面の幅が 900 px 未満の場合は、フィード、記事、概要を 1つずつ表示します。前の一覧には、左上の矢印で戻ります。

| 狭い画面での一覧 | フィードの編集 |
| :--- | :--- |
| ![狭い画面での記事の一覧](Images/App02.png) | ![フィードの編集画面](Images/App03.png) |

## テーブル

テーブル `Feeds` (`ya_feed`) を使います。

| 列 | 内容 |
| :--- | :--- |
| `Url` (`ya_url`) | フィードの URL。500 文字まで |
| `Title` (`ya_title`) | 一覧に表示する名前。空の場合は URL を表示する |
| `LoadedOn` (`ya_loadedon`) | 最後に記事を取得した日時 |

記事はテーブルに保存しません。フィードを選択するたびに取得します。

## 色を変更する場合

`App` の `Formulas` にある次の値を変更します。

| 名前 | 内容 |
| :--- | :--- |
| `nfPrimary` | ヘッダーとボタンの色 |
| `nfAccent` | アイコンとフォーカスの枠の色 |
| `nfRow`、`nfRowSelected` | 一覧の行の色と、選択中の行の色 |

## 1.0.0.0 からの変更

- 記事を画面に埋め込むコンポーネント [Iframe 4 Canvas App](https://github.com/VinnyDyn/Iframe4Canvas) を使わなくなりました。ソリューション `VinnyBControls` を先にインポートする必要はありません。
- フィードの追加、編集、削除をアプリでできるようになりました。
- `Url` 列の長さを 100 文字から 500 文字に変更しました。

## ファイル

| パス | 内容 |
| :--- | :--- |
| `Solutions/WakamikoShinMachi_1_1_0_0.zip` | ソリューション |
| `Solutions/src` | ソリューションを展開したソース |
| `Solutions/WakamikoShinMachi_1_0_0_0.zip` | 以前のバージョン。インポートするには `Libs/VinnyBControls_1_6_3_1_managed.zip` が必要 |

---

Copyright (c) 2022 YA-androidapp(https://github.com/YA-androidapp) All rights reserved.
