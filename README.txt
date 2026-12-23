麻雀収支アプリ LINE共有版（自由幹事登録）

【今回の変更】
- アプリ内に「新規・幹事登録」を追加
- メールアドレスと6文字以上のパスワードで登録
- 登録完了後すぐに幹事として編集可能
- 管理者の承認や登録コードは不要

【重要：Firebase設定】
1. Firebase Consoleで Authentication > Sign-in method を開く
2. 「メール/パスワード」を有効にして保存
3. Realtime Database > ルール に database.rules.json の内容を設定して公開

【Realtime Databaseルール】
{
  "rules": {
    "rooms": {
      "$roomId": {
        ".read": true,
        ".write": "auth != null"
      }
    }
  }
}

【権限について】
登録したアカウントは全員、すべての共有部屋を編集できます。誰でも幹事登録できるため、共有URLを知る人や登録者による点数変更に注意してください。

【公開】
Cloudflare Workersの静的アセットとして公開している場合は、更新した index.html を含むファイル一式を再アップロードしてデプロイしてください。
