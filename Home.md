# backend覚書
* 基本的にFastAPIのポリシーに基づいて設計/実装を進める
  * [FastAPI-React](https://github.com/Buuntu/fastapi-react)
  * [CRUD API実装ハンズオン](https://qiita.com/Butterthon/items/a55daa0e7f168fee7ef0)
* データベースアクセス
  * SQLAlchemy ORM
    * Docker使用時はPostgreSQLへ接続
    * オフライン時/Docker非使用時はSQLiteへ接続
  * PostgreSQL
    * 他データベースシステム(NoSQL含む)と入替可能としておくポリシー
* データベース管理
  * Alembic
    * DBマイグレーションおよび更新管理を実施(Docker container構築時に最新状態へ更新)
    * [開発の途中ですがAlembicを導入します](https://qiita.com/yasunori/items/7073f96481c5fbba6400)
    * [Extend user model and migrations](https://github.com/fastapi-users/fastapi-users/issues/262)
  * バックアップ
    * [Typescript and React with File Upload (typing)](https://stackoverflow.com/questions/64488160/typescript-and-react-with-file-upload-typing)
    * [File uploading in React.js](https://www.geeksforgeeks.org/file-uploading-in-react-js/)
    * [Convert SQL query to CSV file in Python](https://palmo.xyz/post/20200217-sql-to-csv-in-python/)
    * [python - dump csv from sqlalchemy](https://stackoverflow.com/questions/2952366/dump-csv-from-sqlalchemy)
* API管理
  * FastAPI
    * [Request Body](https://fastapi.tiangolo.com/tutorial/body/)
    * [Multiple Parameters](https://fastapi.tiangolo.com/tutorial/body-multiple-params/)
    * [Depends](https://fastapi.tiangolo.com/tutorial/dependencies/)
  * Pydantic
    * データバリデーション、APIレスポンス構築のため使用
      * (理想)backendコンテナの更新を感知して、Docker-compose上でAPIレスポンスを更新
      * (現実)backend/app/api/*/*pyの更新後に、手作業で scripts/update_api.sh を実行してAPIレスポンスを更新
    * [pydantic-to-typescript](https://github.com/phillipdupuis/pydantic-to-typescript)
      * [json2ts](https://github.com/bcherny/json-schema-to-typescript)
      * [Validators](https://pydantic-docs.helpmanual.io/usage/validators/)
    * [SQLAlchemyとPydantic](https://zenn.dev/que9/scraps/270d0434c475b5)
     
    
