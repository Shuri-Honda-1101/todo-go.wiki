# DB定義

## tasks
行うタスクを記録するテーブル
| 列名 | データ型 | 制約 | 説明 |
|-------------|--------------|---------------------|--------------------|
| id | INT | PRIMARY KEY, AUTO_INCREMENT | |
| text | VARCHAR(255) | NOT NULL | タスクの内容 |
| completed_at | DATETIME | DEFAULT NULL | 完了日時 |
| deleted_at | DATETIME | DEFAULT NULL | 論理削除日時 |
| created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | 作成日時(自動入力) |
| updated_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP, ON UPDATE CURRENT_TIMESTAMP | 更新日時(自動入力) |
