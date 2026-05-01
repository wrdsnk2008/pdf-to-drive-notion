# PDF to Drive & Notion - Privacy Policy

Last updated: [今日の日付、例: 2026-05-01]

## English

This Chrome extension ("PDF to Drive & Notion") is designed for personal use to save PDFs from web pages directly to the user's own Google Drive and to record metadata in the user's own Notion database.

### Data Collection

This extension does **not** collect, transmit, or store any user data on the developer's servers. All operations are performed directly between the user's browser and the user's own services (Google Drive, Notion).

### Data Used

The extension accesses the following data, only with the user's explicit authorization:

- **Google account information** (email and name): Used solely to display which account is currently signed in.
- **Google Drive (read/write)**: To list folders, upload PDFs, and read file metadata in the user's own Google Drive.
- **Notion API**: To create entries in the user's own Notion database.
- **Currently active tab URL**: To identify and download the PDF currently open in the browser.
- **PDF binary data**: Read temporarily in memory only to extract metadata such as title and author. Not stored or transmitted elsewhere.

### Data Storage

User-provided settings (such as Notion API tokens, database IDs, and folder preferences) are stored **locally** in the browser using `chrome.storage.local`. They are not sent to any external server other than the user's own configured services.

### Third Parties

This extension does not share data with any third party. All API calls are made directly to:
- `https://www.googleapis.com/` (Google Drive API)
- `https://api.notion.com/` (Notion API)
- The website hosting the PDF being saved

### Permissions Justification

- `identity`: Required for Google OAuth sign-in.
- `activeTab`: To get the URL of the currently active tab when the user clicks the save button.
- `storage`: To save user preferences locally.
- `scripting`: To extract embedded PDF URLs from pages that display PDFs in iframes (such as IEEE Xplore).
- `host_permissions <all_urls>`: To allow PDF downloading from arbitrary websites.

### Contact

For questions or concerns, please open an issue on the GitHub repository.

---

## 日本語

本拡張機能「PDF to Drive & Notion」は、ウェブページで開いているPDFをユーザー自身のGoogle Driveに保存し、Notionデータベースにメタデータと共に記録するための個人向けツールです。

### データ収集

本拡張機能は、開発者のサーバーへのデータ収集・送信・保存を**一切行いません**。すべての処理は、ユーザーのブラウザとユーザー自身が利用するサービス(Google Drive、Notion)との間で直接行われます。

### 利用するデータ

本拡張機能は、ユーザーの明示的な許可のもと、以下のデータにアクセスします:

- **Googleアカウント情報**(メールアドレスと氏名): 現在サインインしているアカウントを表示するためのみに使用
- **Google Drive (読み書き)**: ユーザー自身のGoogle Drive上でフォルダ一覧の取得、PDFのアップロード、ファイルメタデータの読み取り
- **Notion API**: ユーザー自身のNotionデータベースへのページ作成
- **現在のアクティブタブのURL**: 開いているPDFを特定してダウンロードするため
- **PDFバイナリデータ**: タイトルや著者などのメタデータを抽出する目的でのみ、メモリ上で一時的に読み取り。保存や外部送信は一切行わない

### データの保存

ユーザーが入力した設定値(Notion APIトークン、データベースID、フォルダ設定など)は、`chrome.storage.local` によりブラウザ内のローカルストレージに保存されます。ユーザー自身が設定したサービス以外の外部サーバーには送信されません。

### 第三者提供

本拡張機能は、いかなる第三者にもデータを提供しません。すべてのAPI通信は以下に対して直接行われます:
- `https://www.googleapis.com/` (Google Drive API)
- `https://api.notion.com/` (Notion API)
- 保存対象のPDFをホストしているウェブサイト

### 権限の正当性

- `identity`: Google OAuthサインインに必要
- `activeTab`: ユーザーが保存ボタンを押した際に現在のタブのURLを取得
- `storage`: ユーザー設定をローカルに保存
- `scripting`: iframe内にPDFを埋め込んでいるページ(IEEE Xploreなど)から実際のPDF URLを抽出
- `host_permissions <all_urls>`: 任意のウェブサイトからPDFをダウンロードするため

### お問い合わせ

ご質問やご懸念は、GitHubリポジトリのIssueでお願いします。
