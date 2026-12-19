# UM Game Feedback / Whistle-Journal LAB
試合中のUM記録をテストするための静的Webアプリ（非公式）。実名・実際の評価データは入れないでください。

## GitHub Pagesで試す
1. Whistle-Journal のGitHubアカウントで、既存リポジトリとは別に umpire-feedback-test という Public リポジトリを作成。
2. ZIPを展開して、index.html、style.css、app.js、sw.js、manifest.webmanifest、README.md、.nojekyll をリポジトリのルートへアップロードしてコミット。
3. Settings > Pages > Build and deployment > Deploy from a branch > main > /(root) > Save。
4. デプロイが完了したら Pages 設定に表示されるURLを開く。通常は https://whistle-journal.github.io/umpire-feedback-test/ です。
既存サイトには手を加える必要はありません。検索避け用の noindex は認証ではありません。

## 操作
- 試合情報を入力。アンパイアA/Bと1Q～4Qを切替。各メモは独立してブラウザーに自動保存。
- 参考試合時計はQごとに残り時間を設定・開始・停止。切替時は停止します。公式時計ではありません。
- 時刻付きメモはカテゴリ、良かった点/改善点/観察事項、重要フラグを選び、内容を入力して追加。編集・削除可能。スマートフォン標準キーボードの音声入力が利用可能。
- 試合後評価で両者の8項目と総合評価を入力。加重平均を算出。昇格区分の判断は手動。
- 試合履歴から新規試合、検索、編集、削除、印刷/PDF、CSV、JSONバックアップ/復元を実施。
- 初回オンラインアクセス後、対応ブラウザーではオフラインで再表示可能。データは localStorage に保存され、端末・ブラウザー間では共有されません。消去・端末紛失に備え定期的にバックアップしてください。
- テーマ切替ボタンでダークモードを使用できます。

## 評価基準
FIH Guidelines for the Marking of Officials (2024) のアンパイア項目に基づき、国内向けの試案としてコア4項目各17.5%、その他4項目各7.5%（英語除外）。2024版の大会評価尺度をゲーム別に試験適用したもので、JHAの正式基準ではありません。全項目入力時のみ加重平均を計算します。

## PigeonCloud
現段階では実送信・ログイン・サーバー同期はありません。試合履歴の「送信データ確認」でアンパイア1人1レコード形式のJSONを確認できます。実運用時は認証付き中継サーバーでAPIトークンを秘密管理し、PigeonCloudの実際のテーブルID・フィールドID・参照項目に変換してください。record_key を利用した重複防止・更新、送信失敗時の再試行、利用権限、監査ログ、個人情報保護が必要です。公開JavaScriptにAPIトークンを格納してはいけません。
