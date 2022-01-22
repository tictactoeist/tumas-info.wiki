# backend覚書
* 基本的にFastAPIのポリシーに基づいて設計/実装を進める
* データベースアクセス
  * SQLAlchemy ORM
    * Docker使用時はPostgreSQLへ接続
    * オフライン時/Docker非使用時はSQLiteへ接続
  * PostgreSQL
    * 他データベースシステム(NoSQL含む)と入替可能としておくポリシー
* データベース管理
  * Alembic
    * DBマイグレーションおよび更新管理を実施(Docker container構築時に最新状態へ更新)
* API管理
  * Pydantic
    * データバリデーション、APIレスポンス構築のため使用
