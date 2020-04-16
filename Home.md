Welcome to the PhotoN wiki!

# Welcome to the TestPullRequestRepository wiki!

## システム概要

- 画面対応
  - とりあえず、PC版(レスポンシブ)
    - chrome,firefox

- ログイン機能
  - 新規登録(サインアップ)
    - 機能概要+利用規約表示（ぺらいち）いつでもどこからでも飛べる
    - 注意:ID重複
  - ログイン(サインイン)
    - 注意:パスワード忘れ(ガバガバ：強制変更+勝手に表示)

- ログアウト機能(共通どっかにおいとく)
  - セッション

- トップページ
  - マイページ機能
    - プロフィール(表示・編集)
      - 名前
      - Email
      - 自己紹介
    - 自分の投稿一覧(コンテンツ一覧踏襲)
      - 自分の投稿詳細(コンテンツ詳細踏襲)
        - 投稿編集
    - 退会機能
  - コンテンツ一覧表示機能(ログイン画面から)
    - 写真メイン+簡易表示(投稿日、コメント、名前くらいで検索後も同一)
    - 検索機能
      - 名前
      - 投稿日
      - カテゴリ(曖昧)
    - ソート機能(例:カテゴリ順、投稿日時順)
    - ページ遷移
      - (第一候補)もっと見る！！！
      - リロード形式(難易度高め,ライブラリ落ちてそう？)
      - ページネーション(めんどい)
    - コンテンツ詳細表示機能(一覧から)
      - 細かい情報表示(一覧で出せなかったもの全て)
      - ユーザープロフィール
      - 一言コメント
  - 投稿機能
    - 画像投稿
      - カテゴリ(サブタイトル) 一つのみ
      - 一言コメント
      - 投稿時間(システム取得)

### 意見

- 開発者紹介ページ
  - 技術紹介
  - 連絡先

- アイコン付与
  - プロフィールで登録

- システム管理
  - データ削除(アカウント、投稿)

- カテゴリを複数にする

- トップページ、検索画面
  - 選択式

## データベース定義

ADD init create 2020/04/04

 - テーブルの構造 `users`

```sql
CREATE TABLE `users` (
  `user_id` int(11) NOT NULL AUTO_INCREMENT COMMENT 'ユーザーID',
  `user_password` varchar(64) COLLATE utf8_unicode_ci NOT NULL COMMENT 'パスワード',
  `user_name` varchar(50) COLLATE utf8_unicode_ci DEFAULT NULL COMMENT 'ユーザー名',
  `user_email` varchar(100) COLLATE utf8_unicode_ci DEFAULT NULL COMMENT 'Email',
  `user_introduce` varchar(100) COLLATE utf8_unicode_ci DEFAULT NULL COMMENT '自己紹介文',
  `delete_flag` tinyint(1) NOT NULL DEFAULT '0' COMMENT '削除フラグ 0:未削除　1:削除済み',
  `update_date` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新日時',
  `create_date` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '作成日時',
  PRIMARY KEY (`user_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci;
```

 - テーブルの構造 `posted_photos`

```sql
CREATE TABLE `posted_photos` (
  `photo_id` int(11) NOT NULL AUTO_INCREMENT COMMENT '写真ID',
  `user_id` int(11) NOT NULL COMMENT 'ユーザーID',
  `photo_url` varchar(100) COLLATE utf8_unicode_ci NOT NULL COMMENT '写真URL',
  `photo_category` varchar(50) COLLATE utf8_unicode_ci DEFAULT NULL COMMENT 'カテゴリ',
  `photo_comment` varchar(100) COLLATE utf8_unicode_ci DEFAULT NULL COMMENT 'コメント',
  `delete_flag` tinyint(1) NOT NULL DEFAULT '0' COMMENT '削除フラグ 0:未削除　1:削除済み',
  `update_date` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新日時',
  `create_date` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '作成日時',
  PRIMARY KEY (`photo_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci;
```
