# backend覚書
* FAQ
  * ログイン時にBad Gatewayの際はCookieを消去してリロード
* セキュリティチェック
  * Metasploit ( https://www.metasploit.com/ )
  * nmap
* 基本的にFastAPIのポリシーに基づいて設計/実装を進める
  * [FastAPI-React](https://github.com/Buuntu/fastapi-react)
  * [CRUD API実装ハンズオン](https://qiita.com/Butterthon/items/a55daa0e7f168fee7ef0)
* 開発手法
  * ユニットテスト
    * [pytest](https://www.m3tech.blog/entry/pytest-summary)
  * コーディング規約
    * PEP8ベース [PEP 8](https://www.python.org/dev/peps/pep-0008/) [PEP8-ja](https://pep8-ja.readthedocs.io/ja/latest/)
    * ローカル変数およびプライベート変数は_をprefixとする
    * タブは2個スペース
* タスクキュー
  * Celery
    * Canvas (Chains, Groups, Chords, Map & Starmap, Chunks) でタスク順序などを決めて、メイン処理から都度呼び出す
      * Flower ( https://localhost:5555/ )でタスクの状態を確認可能
    * 設定
      * FastAPIとの同居 [CeleryによるPythonベース非同期タスク処理](https://zenn.dev/dhirooka/articles/c8fbc592f89ffc)
      * [【Python】非同期タスクの実行環境+モニタリング環境を作る - Qiita](https://qiita.com/xecus/items/9722b287cc6aee4083ae)
      * [【Python】ローカル環境でCeleryを動かしてみる](https://djangobrothers.com/blogs/python_celery_local/)
    * Workflow設計
      * [django - celery 4.0.0 and Class based task workflow](https://stackoverflow.com/questions/40551478/celery-4-0-0-and-class-based-task-workflow)
      * [Celeryでワークフローを扱う](https://qiita.com/kaki_k/items/c2166323942b651989cc#celery-4%E3%81%AEclass-base%E3%81%AEtask%E3%81%AE%E6%9B%B8%E3%81%8D%E6%96%B9)
* データベースのモデルとバリデーションの流れ
  1. model.pyでモデルを定義する
  1. Alembicでデータベースをマイグレーション
  1. api/v0/*py でDBアクセスのためのバリデーターとAPIの型を定義する
  1. update_api.py でfrontendのためのAPIの型を更新する
  1. システム再起動
  1. frontendのReactJSからAPIへアクセス、backendのFastAPIでバリデーション後、データベースへアクセス可能となる
* データベースアクセス
  * SQLAlchemy ORM
    * Docker使用時はPostgreSQLへ接続
    * オフライン時/Docker非使用時はSQLiteへ接続
    * チューニング https://github.com/andersonrocha0/fastApiAndSqlAlchemySyncVsAsync
  * PostgreSQL
    * 他データベースシステム(NoSQL含む)と入替可能としておくポリシー
* データベース管理
  * Alembic
    * DBマイグレーションおよび更新管理を実施(Docker container構築時に最新状態へ更新)
    * モデル( ./backend/app/db/models.py )を更新するたびにコマンドが必要
      & 適宜alembicの設定ファイル( ./backend/app/dbctrl/env.py )へモデルの定義をimportする
      ```sh
       $ alembic revision --autogenerate -m "Revision Message"
       $ alembic upgrade head
      ``` 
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
        * docker-composeでBackend側でAPI定義を更新してもFrontendのtsファイルを(通常の手順では)更新できないため、手作業の必要あり
        * GraphQLへの移行で上記の型更新問題を解決できる可能性あり
    * [pydantic-to-typescript](https://github.com/phillipdupuis/pydantic-to-typescript)
      * [json2ts](https://github.com/bcherny/json-schema-to-typescript)
      * [Validators](https://pydantic-docs.helpmanual.io/usage/validators/)
    * [SQLAlchemyとPydantic](https://zenn.dev/que9/scraps/270d0434c475b5)
    * [Fast APIでTodoリスト](https://zenn.dev/naoya_kuma/articles/788e83666a4034)
  * Request / Response
     * Requestを受けとる(全てapp/api/v*/*_api.pyで処理)
        * JSONで受けとる場合(プロフィール更新等のPOST)
           1. JSONの階層的なデータ構造をそのままPythonへ読み込む
              * Marshmallow使用 (from marshmallow_sqlalchemy import SQLAlchemyAutoSchema)
           1. Pythonオブジェクト化する
           1. 受けとったPythonオブジェクトのTask向けバリデーションを行う
              * Pydantic使用(from pydantic import BaseModel, ValidationError, validator, Field)
           1. app/workflow/*_tasks.pyへ渡す
        * id等を素の文字列で受けとる場合(URL queryなどのGET)
           1. 受けとったクエリをPythonオブジェクト化する
              * FastAPIのAPIRouter機能を使用
           1. 受けとったPythonオブジェクトのTask向けバリデーションを行う
              * Pydantic使用(from pydantic import BaseModel, ValidationError, validator, Field)
           1. app/workflow/*_tasks.pyへ渡す
     * Response
       1. XXX
       1. XXX
       1. XXX

* API設計
  * HTTPメソッド定義 [RFC 2616: Hypertext Transfer Protocol -- HTTP/1.1](https://www.rfc-editor.org/rfc/rfc2616#section-9)
  * CRUD用
    * 各公開リソースは少なくともCreate, Read, Update, Delete用のAPIを備える
    * UIDによるリソース指定と、認証状態によって各操作の許可・不許可を判断
    * Create = POST, Read = GET, Update = PUT, Delete = DELETE
  * オペレーション用
    * Backend内部の処理へアクセスするためのAPIはCRUD用インターフェースを備えていない場合もある
* GraphQLへの移行を考えつつ実装
  * [GraphQL - FastAPI](https://fastapi.tiangolo.com/advanced/graphql/)
  * FastAPI用GraphQLライブラリを想定 [Strawberry GraphQL](https://strawberry.rocks/)
  * Pros: パフォーマンス・将来性・ReactJSとの親和性・デバッグ容易性・管理容易性(エンドポイントが1つ)・新規環境での柔軟性と信頼性(2012年開発開始)・勉強
  * Cons: オレオレ度向上・ユーザー認証標準の欠落・Swagger UI相当のWebインターフェースの欠落
    * [How to get user auth info in FastAPI, when using `app.add_route()` for GraphQL?](https://stackoverflow.com/questions/61930695/how-to-get-user-auth-info-in-fastapi-when-using-app-add-route-for-graphql)
    * [[Python]Fast APIでTodoリストをつくってみた](https://zenn.dev/naoya_kuma/articles/788e83666a4034)
    * [JWT(JsonWebToken)を使った認証付きGraphQL APIを作る](https://www.aizulab.com/blog/graphql-auth/)
    * [GraphQLの認証をどこでやるか - Qiita](https://qiita.com/petitviolet/items/62d7e0462f85bed3f39b)
    * [GraphQLの認証認可、どこでやるのがいいのか？](https://zenn.dev/ynakamura/scraps/7567b47b105bf2)
    * [GraphQL運営で考えるべきセキュリティ](https://developer.ntt.com/ja/blog/878bdd00-c689-4fde-8473-fa93e8a96ba7)
    * [IBM/openapi-to-graphql: Translate APIs described by OpenAPI Specifications (OAS) into GraphQL](https://github.com/IBM/openapi-to-graphql)
    * [GraphQLが注目を集め始めた理由と、Reactとの相性を考える](https://www.utakata.work/entry/20190128/1548685751)
    * [なぜGraphQLを使うべきではないのか](https://itnews.org/news_contents/why_not_use_graphql)
    * [Authorization | GraphQL](https://graphql.org/learn/authorization/)