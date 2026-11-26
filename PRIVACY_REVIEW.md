# TriClock 広告導入に伴うプライバシー確認

確認日：2026年11月26日（日本時間）

## 対象と変更範囲

サポート専用リポジトリ `sanotomonori-corder/triclock-support` の日英ポリシーとプライバシーFAQを更新。URL・デザイン・その他の機能説明を維持した。TriClock本体は読み取りのみ。app-ads.txtは変更しない。

旧ポリシーには「広告SDK未導入」「広告配信・広告識別子取得・広告目的のトラッキングなし」との包括的な記述があった。広告SDKの通信と端末内での時計・計測処理を区別する説明に置き換えた。FAQにもSDKによる情報処理を追記した。

## 実装で確認できたこと

- Package.resolvedとローカル実機向けビルド成果物：Google Mobile Ads SDK 13.13.0、UMP 3.1.0。
- AdMobConfiguration：Debug/Releaseとも公式テストバナーIDを返す。本番広告IDは定義されているが現在の広告要求には使用しない。
- 広告の対象：iPhone縦、iPad縦・横。iPhone横では要求しない。バナーは320×50pt。空き領域・操作・表示条件による制限がある。インタースティシャル・リワードの使用は見つからない。
- AdMobBanner：`npa=1`、publisher privacy personalization disabled、publisher first-party ID disabled、coarse location collection disabled。
- UMPが広告要求可能と判定した状態でSDK初期化と広告要求を行う。テスト広告や非パーソナライズ設定は、SDKが無通信・無収集であることを意味しない。
- UMP：起動時に同意情報更新、必要な同意フォームを表示。再選択フォームはAdvancedSettingsView内の「広告のプライバシー設定 / Ad Privacy Settings」から開く。UMPが入口を必要と判定した場合のみ表示。
- 同意の具体的なボタン構成はGoogle側メッセージ設定に依存し、ソースには固定されていない。ポリシーでは「フォームに用意された選択肢」として条件付きで記載。
- ATTの許可要求コード・NSUserTrackingUsageDescriptionは見つからない。UMP同意はATT許可と同一ではない。
- 設定・計測状態・ラップ・プリセットを広告リクエストへ明示的に渡す処理は見つからない。

## App Store Connect：申告の見直し一覧

「データを収集しない」の旧回答をそのまま維持せず、配布する最終ビルドに含まれるSDKと実際の設定に照らして確認する。以下は確認対象であり、全項目を無条件に「収集する」とする最終回答ではない。

| データ型 | ローカルSDKマニフェストの記載 | TriClockでの申告判断に必要な確認 |
|---|---|---|
| デバイスID | GMA：ユーザーに関連付ける／トラッキング用途あり。第三者広告・開発者広告・解析 | IDFA等の実際の取得・送信、ATT状態、その他のアプリ／開発者識別子。SDKの一般的宣言だけで追跡有無を決めない |
| 広告データ | GMA：関連付けあり。第三者広告・開発者広告・解析 | 表示・反応データの収集、目的と関連付け |
| 製品の操作 | GMA：関連付けあり。第三者広告・開発者広告・解析。UMP：関連付けなし、App Functionality | 広告・アプリの操作と同意フォームの操作を区別 |
| クラッシュデータ | GMA：関連付けなし、解析 | 実際の診断送信と利用目的 |
| パフォーマンスデータ | GMA：関連付けなし、第三者広告・開発者広告・解析。UMP：関連付けなし、App Functionality | SDKの実際の送信・用途 |
| その他の診断データ | GMA：関連付けなし、第三者広告・開発者広告・解析 | 実ビルドと設定に対応する診断情報 |
| おおよその位置情報 | GMA：関連付けあり、第三者広告・開発者広告・解析。UMP：関連付けなし、App Functionality | GMA側のcoarse location collectionを無効化済み。UMPの地域判定やIP由来情報まで無収集とは断定しない |
| IPアドレス・端末／OS情報・同意情報 | SDK公式資料や処理内容に基づく確認対象 | IPを一律に「正確な位置情報」等に分類せず、用途・保持・他データとの関連付けに応じてAppleの定義で分類 |
| 問い合わせのメールアドレス・本文・添付 | 開発者が利用者からメールで受け取る | 任意開示の例外条件や運用を別途確認。アプリの自動収集とは区別 |

上記マニフェストの「関連付けなし／トラッキングなし」を記載した各項目でも、第三者の実際の処理と最終構成に基づく確認が必要。現行アプリ自身のPrivacyInfo.xcprivacyはNSPrivacyTracking=false、CollectedDataTypes空だが、それだけでSDK込みの「収集なし」を証明しない。最終ArchiveのPrivacy ReportとSDKマニフェストを統合して確認する。

更新対象はデータ型だけでなく、利用目的、ユーザーとの関連付け、トラッキングへの使用、プライバシーポリシーURL。UMP同意とATTは別に判断する。App Store Connectへの設定変更は本作業では行っていない。

## 本番広告前に残る確認

1. AdMob管理画面の地域別メッセージ、同意／拒否／詳細設定、広告事業者、制限付き広告の設定。管理画面は今回未確認。
2. 実機の地域・同意／拒否・再選択・OS権限の組み合わせにおける通信。実通信のキャプチャは未実施。
3. Googleのデータ開示ページは調査時点で13.12.0を説明し、実装は13.13.0。最終SDKの変更・マニフェストと照合する。
4. ATTが必要な追跡を行うか。行うなら許可要求と拒否時の動作を別途整備する。npa設定だけでATT不要とは断定しない。
5. アプリのInfo.plistにあるポリシーURLは `https://sanotomonori-corder.github.io/triclock-privacy/`。今回更新した `/triclock-support/privacy/` と一致しない。本体は変更禁止のため未修正。配布前にリンク先整合を取る。
6. 本番広告へ変更する前に、「現在はテスト広告のみ」のポリシー記述も実際のリリース内容に合わせて再更新する。
7. app-ads.txtの公開・AdMob認識は別作業。本作業は内容・公開場所とも変更しない。
8. App Store Connectの現状と最終申告、問い合わせデータの保存期間・削除対応などの運用は未確認。根拠のない保持期間や第三者送信の不存在をポリシーに追加しない。

## 公式資料

- https://developers.google.com/admob/ios/privacy/data-disclosure
- https://developers.google.com/admob/ios/privacy
- https://policies.google.com/privacy
- https://policies.google.com/technologies/partner-sites
- https://support.google.com/admob/answer/10502938
- https://support.google.com/admob/answer/7676680
- https://support.google.com/admob/answer/10105530
- https://developer.apple.com/app-store/app-privacy-details/

Googleの一般的SDK資料・マニフェストの宣言と、現在のTriClockで実際に発生した収集は同義ではない。最終申告は配布ビルドと実運用に基づき行う。
