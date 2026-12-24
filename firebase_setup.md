# Firebase版セットアップ手順

## 1. Firebaseプロジェクト
Firebase Consoleで新しいプロジェクトを作成。

## 2. Firestore Database
Build → Firestore Database → Create database。
まずはProduction modeを選択。

## 3. Authentication
Build → Authentication → Get started → Sign-in method → Email/Passwordを有効化。
Users → Add user で管理者アカウントを1つ作成。

## 4. Webアプリ登録
Project settings → Your apps → Web（</>）を追加。
表示された firebaseConfig を `index.html` と `admin.html` の `firebaseConfig` に同じように貼り付ける。

## 5. Firestoreデータ
コレクション名は `challenge_tasks`。
管理ページから追加するので、手入力で作る必要はありません。

## 6. Firestore Rules
公開ルーレットは未達成課題を読める必要があります。
管理ページの追加・削除・達成更新は管理者だけにするため、次のRulesをFirestore Rulesに入れてください。

rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /challenge_tasks/{taskId} {
      allow read: if true;
      allow update, delete, create: if request.auth != null;
    }
  }
}

※このルールではログイン済みユーザーなら管理操作ができます。管理者アカウントを自分だけ作る運用なら十分シンプルです。
より厳密に管理者だけに限定する場合は、Firebase AuthenticationのユーザーUIDをRulesに固定します。

## 7. 動作確認
1. admin.htmlを開く
2. 管理者メール・パスワードでログイン
3. お題を追加
4. index.htmlを開く
5. 残り件数が増えていることを確認
6. ルーレット → 達成
7. 次回、そのお題が候補から消えることを確認

## 8. 公開
GitHub Pages等でも公開できます。
Firebase Hostingを使う場合はFirebase CLIからデプロイしてください。

### 注意
firebaseConfigに秘密鍵は含まれていません。Webアプリの設定値として公開されるものです。
ただしFirestore Rulesがセキュリティの本体なので、Rulesを必ず設定してください。
