## みんなで香典集計

### 1. 概要
  - **目的**
    - 通夜・葬儀でいただいた香典の情報を複数の投稿者で分担して入力し、入力された情報を一元管理のもとで集計することを目指します。
      - 複数の投稿者が、自身が所有するスマートフォンで、通夜・葬儀でいただいた香典の情報を投稿
      - 管理者が、自身が所有するスマートフォンで、全体の集計を確認
  - **範囲**
    - **投稿者**
      - 香典の情報を投稿する権限と、自身の投稿の編集と削除の権限を持つユーザー
      - あらかじめ設定された「ゲスト１」～「ゲスト５」
    - **管理者**
      - 投稿者を招待する権限と、投稿の集計を管理する権限を持つユーザー
      - あらかじめ設定された「集計担当」

### 2. 機能要件
  - **投稿者機能**
     - 香典の「氏名・金額・住所・電話・備考」の投稿
     - 投稿の編集と削除
     - 投稿件数と合計金額の表示
  - **管理者機能**
    - QRコードによる投稿者の招待
    - 投稿総数と合計金額の確認
    - 投稿者別の投稿件数と合計金額の表示

### 3. データ要件
  - **usersテーブル**

    | カラム名 | データ型 | 制約 | 説明 |
    |---|---|---|---|
    | id | bigint | PRIMARY KEY | 投稿者・管理者の一意な識別子 |
    | name | string || 投稿者・管理者の名前|
    | created_at | timestamp(6) without time zone | not null | 設定日時 |
    | updated_at | timestamp(6) without time zone | not null | 編集日時 |

  - **postsテーブル**

    | カラム名 | データ型 | 制約 | 説明 |
    |---|---|---|---|
    | id | bigint | PRIMARY KEY | 投稿の一意な識別子 |
    | name | string || 氏名 |
    | amount | integer || 金額 |
    | address | string || 住所 |
    | tel | string |  | 電話 |
    | others | string || 備考 |
    | user_id | bigint | FOREIGN KEY (users.id) | 投稿者・管理者を参照する外部キー |
    | created_at | timestamp(6) without time zone | not null | 投稿日時 |
    | updated_at | timestamp(6) without time zone | not null | 編集日時 |

  - **初期データ**
    - 初回起動時に以下のデータを自動生成
    ```ruby
    USERS = %w[ゲスト１ ゲスト２ ゲスト３ ゲスト４ ゲスト５ 集計担当].freeze
    USERS.each do |user_name|
      User.find_or_create_by(name: user_name)
    end
    ```

### 4. システム要件
  - **技術スタック**
    - プログラミング言語：Ruby 3.3.0
    - フレームワーク：Ruby on Rails 7.2.3.1
    - データベース：PostgreSQL 14.20
    - バージョン管理：
      - Git（ソースコードのローカルバージョン管理）
      - GitHub（リモートリポジトリのホスティング）
      - GitHub Container Registry（Dockerイメージの保存とバージョン管理）
    - コンテナ化：Docker Compose（開発環境と本番環境を統一）
    - ホスティング：Render（公開停止）
    - CI/CD：
      - GitHub Actions（テスト・ビルド）
        - テスト：Minitestを用いた単体・機能・統合テスト
        - ビルド：DockerイメージのビルドとGitHub Container Registryへのプッシュ
      - Render（公開時のデプロイ）
        - デプロイ：ビルド済みDockerイメージをRender APIを利用して自動トリガー

  - **インフラ要件（公開時）**
    - サーバー構成：Puma, PostgreSQLサーバー
    - ネットワーク要件：RenderによるホスティングとDNS管理

  - **開発環境**
    - OS：Windows 10
    - エディタ/IDE：Visual Studio Code
    - コンテナ開発環境：Docker Compose
    - バージョン管理の方法：
      - ブランチ戦略
        - mainブランチと作業ブランチ（featブランチやtestブランチなど）に分けて管理
        - Pull Requestを通してmainブランチにマージ
        - 現在は個人開発であるため、コードレビューは任意で行うことが可能
      - コミットメッセージ規約
        - Conventional Commits (feat, fix, testなどを使用)

### 5. 公開状況
  - このWebアプリはポートフォリオとしての公開を停止しています。ソースコードは[https://github.com/vinylhousegarage/device_expansion](https://github.com/vinylhousegarage/device_expansion)で公開しています。

### 6. ライセンス
  - このプロジェクトのソースコードは [MIT License](public/LICENSE) のもとで公開されています。
