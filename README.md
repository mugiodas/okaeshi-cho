# お祝い帳 PWA

夫婦で共有する「お祝い・お返し（内祝い）・お年玉」の送付/受領履歴管理Webアプリ。
モバイルファーストのPWAで、ホーム画面に追加してアプリのように使えます。ランニングコスト0円。

## ファイル構成

| ファイル | 役割 |
|---|---|
| `index.html` | アプリ本体（単一ファイル。UI・ロジック全部入り） |
| `manifest.webmanifest` | PWAマニフェスト |
| `sw.js` | Service Worker（オフライン起動用キャッシュ） |
| `icon-192.png` / `icon-512.png` | アプリアイコン |

外部ライブラリ依存なし（バニラJS）。共有を有効化したときだけ Firebase SDK をCDNから読み込みます。

## 使い方

1. HTTPSで配信されたURLをスマホで開く（下記「公開方法」）
2. ブラウザのメニューから「ホーム画面に追加」
3. 初回はサンプルデータ入り。設定タブから「全データを空にする」か、そのまま書き換えて使う

未設定の間は `localStorage` に保存され、その端末だけで動作します。

## 夫婦共有（ログイン画面なし）

共有は Firestore + 匿名認証（Anonymous Auth）方式です。ログイン画面は出ません。
推測不能なランダムな「世帯コード」を知っている端末だけが同じデータを読み書きし、
変更はリアルタイムに相手へ反映されます。共有リンクは鍵と同じ扱いにしてください。

### セットアップ（初回のみ・無料・約5分）

1. https://console.firebase.google.com でプロジェクトを作成（無料Sparkプラン）
2. 「Firestore Database」を作成（本番モード、ロケーションは asia-northeast1 推奨）
3. 「Authentication」→ ログイン方法 →「匿名」を有効化
4. プロジェクト設定 → マイアプリ → ウェブアプリ（`</>`）を追加し、`firebaseConfig` をコピー
5. Firestore の「ルール」に下記を貼って公開
6. アプリの設定タブに `firebaseConfig` のJSONを貼って「共有を開始する」
7. 「共有リンクをコピー」して相手に送る。相手がリンクを開くと自動で同じデータに接続されます

### Firestore セキュリティルール（匿名認証・世帯コード方式）

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /households/{householdId} {
      allow get, create, update:
        if request.auth != null
        && householdId.size() >= 24;
      allow list, delete: if false;
    }
  }
}
```

- 一覧取得（list）は禁止なので、世帯コードを知らない人はデータを探せません
- 世帯コードは36文字のランダム値（約144bit）で、総当たりは現実的ではありません
- 弱点：リンクが漏れると第三者も読み書きできます。漏れたら設定タブで共有を解除し、
  新しい世帯コードで共有し直してください

### 代替：Googleログインで夫婦2人のメールだけ許可する版

ログイン画面を許容できる場合はこちらがより堅い構成です。
Authentication で「Google」を有効化し、`index.html` の `signInAnonymously()` を
`signInWithPopup(new firebase.auth.GoogleAuthProvider())` に差し替えたうえで、
ルールを以下にします（メールアドレスを2人のものに置換）。

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    function isCouple() {
      return request.auth != null
        && request.auth.token.email in [
          'husband@example.com',
          'wife@example.com'
        ]
        && request.auth.token.email_verified == true;
    }
    match /households/{householdId} {
      allow get, create, update: if isCouple();
      allow list, delete: if false;
    }
  }
}
```

## データ構造

端末内では1つのJSONとして保持します。共有時は Firestore の `households/{世帯コード}`
ドキュメントに、記録をID別のマップ（`contacts/{id}`・`transactions/{id}`）として保存し、
変更した記録だけを書き込みます。オフライン中の入力は接続後に記録単位で合流するため、
相手の追加分を消しません（旧形式の `state` フィールドは初回接続時に自動変換）。

```jsonc
{
  "contacts": [          // 人物・世帯マスタ
    { "id": "...", "name": "山田 太郎", "relationship": "甥",
      "household_id": "山田家", "side": "夫側|妻側|共通",
      "birth_year": 2018, "address_memo": "", "notes": "" }
  ],
  "transactions": [      // やり取り履歴
    { "id": "...", "date": "2026-11-02", "type": "GIFT_OUT|GIFT_IN",
      "category": "お祝い|お返し|お年玉|香典・お見舞い|その他",
      "event_name": "出産祝い", "contact_id": "...", "amount": 30000,
      "item_detail": "", "related_transaction_id": null,
      "status": "DONE|IN_PROGRESS|NEED_RETURN",
      "handled_by": "夫|妻|共通", "noshi_memo": "", "updated_at": "2026-11-02" }
  ],
  "otoshidama_rules": {  // 学年区分ごとの推奨金額
    "preschool": 1000, "elem_low": 3000, "elem_high": 5000,
    "junior_high": 5000, "high_school": 10000, "adult": 10000
  },
  "prepared": { "2027": { "contactId": true } }  // お年玉準備チェック
}
```

同じ記録を同時に編集した場合は後勝ちですが、別の記録同士は互いを消しません。

## 公開方法（どれも無料）

PWAとしてインストールするにはHTTPS配信が必要です。

- **GitHub Pages**: このフォルダの中身をリポジトリに置いて Pages を有効化
- **Firebase Hosting**: `firebase deploy`（共有用プロジェクトと同居可）
- **Cloudflare Pages / Netlify**: フォルダをドラッグ&ドロップ

コード自体は公開されても問題ありません（データは localStorage / Firestore 側にあります。
ただし `firebaseConfig` は共有リンク内に含まれるため、リンクの取り扱いに注意）。

## 機能一覧

- ホーム：お返し待ち・手配中アラート（担当バッジ付き、ワンタップ処理）、
  今年の贈り合い（人物別・カテゴリ別・夫側/妻側/共通の内訳）、
  お年玉シミュレーター（年齢・学年・推奨額、必要合計、新札の枚数内訳、ポチ袋枚数、準備チェック、一括登録）
- 履歴：時系列一覧、夫側/妻側/共通・お返し待ちのみ・年・カテゴリ・区分・キーワードのフィルタ、
  詳細から「お返しを登録」（半返し自動入力、元のお祝いは自動で完了）
- 名簿：夫側/妻側/共通フィルタ、検索、詳細（住所コピー、履歴、贈受バランス、学年・推奨額）、追加/編集/削除
- 設定：お年玉ルール編集（即時反映）、共有設定、JSON/CSVエクスポート、JSONインポート、
  サンプルリセット、全データ削除、ホーム画面追加
