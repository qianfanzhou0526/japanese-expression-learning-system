[日本語](#japanese) | [English](#english)

<a id="japanese"></a>

# 日本語表現学習システム V1

日本語表現を登録し、段階的な間隔で復習するための、個人向けローカル学習システムです。

## プロジェクト概要

日常生活・業務・映像作品などで出会った日本語表現を登録し、中国語の例文だけを見て日本語表現を思い出す「アクティブリコール」形式で復習します。復習結果(正解・不正解)に応じて、システムが次回の復習日と学習段階を自動で管理します。

## 開発目的

- 学習した表現がメモ等に分散し、復習時期を管理しにくいという課題を解決する
- 理解するだけでなく、自分で日本語を想起できるかを確認する機会をつくる
- 苦手な表現(累計誤答回数が多い表現)を優先して出題し、学習効率を高める
- 生成 AI に依存しない学習機能を確立し、将来の拡張の基盤とする

## V1 の対象範囲

- 単一利用者による、Windows PC 上でのローカル利用
- 表現の登録・復習・検索・編集・削除と、学習状況の表示
- 対象外: AI / LLM API との連携、デスクトップアプリ化、認証・複数ユーザー管理

## 主な機能

| 画面 | 機能 |
| --- | --- |
| ホーム | 本日の復習対象件数と登録表現数を表示し、各画面へ移動する |
| 新規登録 | 中国語例文・日本語表現・表現及び中国語意味・備考を登録する(表現 ID は自動採番) |
| 復習 | 本日の復習対象を累計誤答回数の多い順に1件ずつ出題し、「答えを見る」の後に正解・不正解を自己採点する |
| 表現検索 | 表現 ID(完全一致)またはキーワード(部分一致)で登録済みの表現を検索する |
| 編集 | 検索結果から選択した表現の内容を編集する(学習の進捗は変更しない) |
| 削除 | 確認後に表現を削除する(復習画面・表現検索画面から実行可能) |

## 学習ステージの概要

各表現は以下の学習ステージを持ちます。1つの表現を採点できるのは1日1回までです。

| ステージ | 復習間隔 | 次のステージへの条件 | 不正解の場合 |
| --- | --- | --- | --- |
| NEW | 登録の翌日に初回出題 | 初回の採点後に DAILY へ | DAILY へ |
| DAILY | 翌日 | 5回連続正解で WEEKLY へ | DAILY のまま連続正解数を 0 に戻す |
| WEEKLY | 7日後 | 5回連続正解で MONTHLY へ | DAILY へ戻る |
| MONTHLY | 翌月の同日(存在しない日は月末) | 5回連続正解で MASTERED へ | DAILY へ戻る |
| MASTERED | 出題しない(定着済み) | ― | ― |

復習日を過ぎても未実施の表現は、誤答とは扱わず、翌日以降も復習対象として残ります。

## 使用技術

| 分類 | 技術 |
| --- | --- |
| バックエンド | Java 17、Spring Boot、Spring Data JPA |
| データベース | SQLite |
| フロントエンド | Vue 3、TypeScript、Vue Router |
| フロントエンドのビルド | Vite |
| ビルドツール | Maven(Maven Wrapper)、npm |

## システム構成

開発時と通常利用時で、画面の配信方法が異なります。

```text
開発時:
  ブラウザ → Vite 開発サーバー(localhost:5173) ─ /api/** をプロキシ → Spring Boot(127.0.0.1:8080) → SQLite

通常利用時:
  ブラウザ → Spring Boot(127.0.0.1:8080) ─ 画面(Vue のビルド成果物) + REST API(/api/**) → SQLite
```

- 画面と REST API は同じ場所から配信されるため、CORS の設定は不要です。
- バックエンドはこの PC 内(`127.0.0.1`)でのみ待ち受け、他の PC からはアクセスできません。

## ディレクトリ構成

```text
japanese-learning-system/
├─ backend/          バックエンド(Spring Boot)
│  ├─ src/           ソースコードとテスト
│  └─ data/          SQLite データベースの保存場所(Git 管理対象外)
├─ frontend/         フロントエンド(Vue 3 + TypeScript)
├─ docs/             設計書(要件定義書・基本設計書・詳細設計書)
├─ start-v1.cmd      V1 通常利用時の起動スクリプト
└─ README.md
```

フロントエンド固有の内容は [frontend/README.md](frontend/README.md) を参照してください。

## 必要な環境

- Java 17
- Node.js(22.18 以上、または 24.12 以上。フロントエンドのビルド・開発時のみ)

Windows PowerShell で `npm` の実行が制限される場合は、`npm.cmd` を使用してください。

## 開発時の起動方法

バックエンドとフロントエンドの開発サーバーを、それぞれ起動します。

```powershell
# バックエンド
cd backend
.\mvnw.cmd spring-boot:run

# フロントエンド(別のターミナルで実行)
cd frontend
npm.cmd install   # 初回のみ
npm.cmd run dev
```

ブラウザで `http://localhost:5173/` を開きます。

## ビルド手順(通常利用のための準備)

初回、およびソースコードを更新したときに実行します。

### 1. フロントエンドのビルド

```powershell
cd frontend
npm.cmd install   # 初回のみ
npm.cmd run build
```

ビルド結果は `frontend/dist/` に出力されます。

### 2. バックエンドのパッケージ

```powershell
cd backend
.\mvnw.cmd package
```

- バックエンドの自動テストを実行した後、実行用の JAR(`backend/target/japanese-learning-<バージョン>.jar`)を作成します。
- このとき `frontend/dist/` の内容が JAR に取り込まれます。必ず手順1の後に実行してください。
- 自動テストはテスト専用の SQLite DB を使用し、利用中のデータには影響しません。

## V1 通常利用時の起動方法

通常利用の前に、上記の「ビルド手順」(フロントエンドのビルドとバックエンドのパッケージ)を完了しておく必要があります。

開発用のバックエンド(`mvnw.cmd spring-boot:run`)と通常利用時のアプリは、どちらもポート 8080 を使用します。同時には起動できないため、通常利用時は開発用のバックエンドを停止してください。

### start-v1.cmd を使う場合

プロジェクト直下の `start-v1.cmd` をダブルクリック、またはコマンドプロンプトから実行します。

- `start-v1.cmd` は、ビルド・パッケージ済みのアプリを起動するためのものです。ビルド自体は行いません。
- `backend/target` 内の実行用 JAR を自動で検出し、`backend` フォルダで起動します。数秒後に既定のブラウザで `http://localhost:8080/` を開きます。
- ブラウザが先に開いて画面が表示されない場合は、少し待ってから再読み込みしてください。
- 終了するには、起動したウィンドウで Ctrl+C を押すか、ウィンドウを閉じます。
- 実行用 JAR が見つからない場合や、複数見つかった場合は、メッセージを表示して終了します(複数の場合は `mvnw.cmd clean package` で作り直してください)。

### 手動で起動する場合

```powershell
cd backend
java -jar target\japanese-learning-0.0.1-SNAPSHOT.jar   # ファイル名はバージョンにより異なる
```

データベースのパスは `backend` フォルダを基準に解決されるため、必ず `backend` フォルダで起動してください。

## データの保存場所

学習データは次の SQLite ファイルに保存されます(初回起動時に自動作成)。

```text
backend/data/japanese_expression_learning.db
```

このファイルは Git の管理対象外です。バックアップする場合は、システムを停止した状態でファイルをコピーしてください。

## 設計書

要件定義書・基本設計書(機能・画面、データベース、API)・詳細設計書は `docs/` にあります。実装はこれらの設計書に基づいています。

## 今後の予定

V1 では AI / LLM API との連携およびデスクトップアプリ化を対象外としています。今後は以下を検討しています。

- V2: デスクトップアプリ化(開発環境を個別に準備せずに利用できる配布形態)
- V3: 利用者自身の API キーによる AI API 連携(学習コンテンツの生成)


---

<a id="english"></a>

# Japanese Expression Learning System V1

A local learning application for personal use for recording Japanese expressions and reviewing them at progressively longer intervals.

## Project Overview

Record Japanese expressions encountered in everyday life, at work, or in films and other video content, then review them through active recall: use only a Chinese example sentence as a prompt to recall the Japanese expression. Based on each review result (correct or incorrect), the system automatically manages the next review date and learning stage.

## Project Goals

- Address the difficulty of tracking review schedules when learned expressions are scattered across notes and other sources.
- Provide opportunities to check whether you can actively recall Japanese expressions, beyond simply understanding them.
- Improve learning efficiency by prioritizing expressions with a higher cumulative incorrect answer count.
- Establish learning functionality that does not depend on generative AI, providing a foundation for future extensions.

## V1 Scope

- Local use by a single user on a Windows PC.
- Creating, reviewing, searching, editing, and deleting expressions, as well as viewing learning progress.
- Out of scope: AI / LLM API integration, desktop application packaging, authentication, and multi-user management.

## Key Features

| Screen | Functionality |
| --- | --- |
| Home | Displays the number of expressions due for review today and the total number of registered expressions, with navigation to each screen. |
| New Expression | Creates an entry with four fields: a Chinese example sentence, the Japanese expression to recall, a separate field for expressions and their Chinese meanings, and notes. Expression IDs are assigned automatically. |
| Review | Presents expressions due for review today one at a time, ordered by cumulative incorrect answer count in descending order. After selecting "Show Answer," the user marks their response as correct or incorrect. |
| Expression Search | Searches registered expressions by expression ID (exact match) or keyword (partial match). |
| Edit | Edits the content of an expression selected from the search results without changing its learning progress. |
| Delete | Deletes an expression after confirmation, from either the Review or Expression Search screen. |

## Learning Stages

Each expression has one of the following learning stages. Each expression can be graded at most once per day.

| Stage | Review Interval | Condition for Advancing to the Next Stage | On an Incorrect Answer |
| --- | --- | --- | --- |
| NEW | First review on the day after registration | Moves to DAILY after the first graded review | Moves to DAILY |
| DAILY | The next day | Advances to WEEKLY after 5 consecutive correct answers | Remains at DAILY and resets the consecutive correct answer count to 0 |
| WEEKLY | After 7 days | Advances to MONTHLY after 5 consecutive correct answers | Returns to DAILY |
| MONTHLY | The same date in the following month (or the last day of that month if the date does not exist) | Advances to MASTERED after 5 consecutive correct answers | Returns to DAILY |
| MASTERED | No further reviews (mastered) | ― | ― |

Expressions that remain unreviewed after their scheduled date are not marked incorrect. They remain due for review on subsequent days.

## Technology Stack

| Category | Technology |
| --- | --- |
| Backend | Java 17, Spring Boot, Spring Data JPA |
| Database | SQLite |
| Frontend | Vue 3, TypeScript, Vue Router |
| Frontend Build | Vite |
| Build Tools | Maven (Maven Wrapper), npm |

## System Architecture

The frontend is served differently during development and when running the packaged application.

```text
Development:
  Browser → Vite development server (localhost:5173) ─ proxy /api/** → Spring Boot (127.0.0.1:8080) → SQLite

Packaged application:
  Browser → Spring Boot (127.0.0.1:8080) ─ Frontend (Vue build output) + REST API (/api/**) → SQLite
```

- During development, the browser sends frontend and API requests to the Vite development server at `http://localhost:5173/`. Vite proxies `/api/**` requests to Spring Boot at `http://127.0.0.1:8080`. Requests are same-origin from the browser's perspective, so no backend CORS configuration is required for this setup.
- When running the packaged application, Spring Boot serves both the built frontend and the REST API from the same origin. No Vite server or CORS configuration is required for this setup.
- The backend listens only on this PC's loopback address (`127.0.0.1`) and cannot be accessed from other PCs.

## Directory Structure

```text
japanese-learning-system/
├─ backend/          Backend (Spring Boot)
│  ├─ src/           Source code and tests
│  └─ data/          SQLite database storage (excluded from Git)
├─ frontend/         Frontend (Vue 3 + TypeScript)
├─ docs/             Design documents (requirements specification, high-level design, and detailed design)
├─ start-v1.cmd      Startup script for the packaged V1 application
└─ README.md
```

For frontend-specific information, see [frontend/README.md](frontend/README.md).

## Prerequisites

- Java 17
- Node.js (22.18 or later, or 24.12 or later; required only for frontend builds and development)

If Windows PowerShell restricts execution of `npm`, use `npm.cmd` instead.

## Running in Development

Start the backend and frontend development servers separately.

```powershell
# Backend
cd backend
.\mvnw.cmd spring-boot:run

# Frontend (run in a separate terminal)
cd frontend
npm.cmd install   # First run only
npm.cmd run dev
```

Open `http://localhost:5173/` in your browser.

## Building the Application

Run these steps before first use and whenever the source code is updated.

### 1. Build the Frontend

```powershell
cd frontend
npm.cmd install   # First run only
npm.cmd run build
```

The build output is written to `frontend/dist/`.

### 2. Package the Backend

```powershell
cd backend
.\mvnw.cmd package
```

- The packaging command runs the backend's automated tests, then creates an executable JAR (`backend/target/japanese-learning-<version>.jar`).
- The contents of `frontend/dist/` are included in the JAR. Always complete step 1 before running this step.
- Automated tests use a dedicated SQLite test database and do not affect your existing learning data.

## Running the Packaged V1 Application

Before starting the packaged application, complete the steps in Building the Application above: build the frontend and package the backend.

The development backend (`mvnw.cmd spring-boot:run`) and the packaged application both use port 8080. They cannot run simultaneously, so stop the development backend before starting the packaged application.

### Using start-v1.cmd

Double-click `start-v1.cmd` in the project root, or run it from Command Prompt.

- `start-v1.cmd` launches the application after it has been built and packaged. The script does not build the application.
- It automatically detects the executable JAR in `backend/target` and launches it with `backend` as the working directory. After a few seconds, it opens `http://localhost:8080/` in the default browser.
- If the browser opens before the application is ready and the page does not load, wait briefly and refresh.
- To stop the application, press Ctrl+C in the window that opened, or close the window.
- If no executable JAR is found, or if multiple executable JARs are found, the script displays a message and exits. If multiple JARs are found, rebuild with `mvnw.cmd clean package`.

### Starting Manually

```powershell
cd backend
java -jar target\japanese-learning-0.0.1-SNAPSHOT.jar   # The filename depends on the version
```

The database path is resolved relative to the `backend` directory, so always launch the application from that directory.

## Data Storage

Learning data is stored in the following SQLite file, which is created automatically on first startup.

```text
backend/data/japanese_expression_learning.db
```

This file is excluded from Git. To back up your data, stop the application and copy the file.

## Design Documents

The `docs/` directory contains the requirements specification, high-level design documents (features and screens, database, and API), and detailed design documents. The implementation is based on these documents.

## Future Plans

AI / LLM API integration and desktop application packaging are outside the scope of V1. The following are under consideration for future versions:

- V2: Desktop application packaging, providing a distribution format that does not require users to set up a development environment separately.
- V3: AI API integration using the user's own API key to generate learning content.
