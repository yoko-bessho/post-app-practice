## 投稿アプリ
### テーブル定義書


posts（投稿）

| カラム名 | データ型 | 制約 | 説明 |
|:--|:--|:--|:--|
| id | BIGINT | PRIMARY KEY, AUTO_INCREMENT| 投稿を１件ずつ区別する番号 |
| user_id | BIGINT | NOT NULL, FOREIGN KEY | 投稿したユーザー |
| category_id | BIGINT | NOT NULL, FOREIGN KEY |  投稿のカテゴリ |
| title | VARCHAR(255) | NOT NULL | 投稿のタイトル |
| content | TEXT | NOT NULL | 投稿の本文 |
| created_at | TIMESTAMP | NOT NULL | 登録した日時 |
| updated_at | TIMESTAMP | NOT NULL | 最後に書き換えた日時 |


categories（カテゴリ）

| カラム名 | データ型 | 制約 | 説明 |
|:--|:--|:--|:--|
| id | BIGINT | PRIMARY KEY, AUTO_INCREMENT| カテゴリを１つずつ区別する番号 |
| name| VARCHAR(255) | NOT NULL | カテゴリの名前 |
| created_at | TIMESTAMP | NOT NULL | 登録した日時 |
| updated_at | TIMESTAMP | NOT NULL | 最後に書き換えた日時 |

users（ユーザー）

| カラム名 | データ型 | 制約 | 説明 |
|:--|:--|:--|:--|
| id | BIGINT | PRIMARY KEY, AUTO_INCREMENT| 利用者の一人ずつ区別する番号 |
| name | VARCHAR(255) | NOT NULL | 利用者の名前 |
| email | VARCHAR(255) | NOT NULL, UNIQUE, email | |
| email_verified_at | TIMESTAMP | - | メール認証の日時 |
| password | VARCHAR(255) | NOT NULL | パスワード |
| rememberToken | VARCHAR(255) | NOT NULL | ログイン状態を保持するための認証トークン |
| created_at | TIMESTAMP | NOT NULL | 登録した日時 |
| updated_at | TIMESTAMP | NOT NULL | 最後に書き換えた日時 |
