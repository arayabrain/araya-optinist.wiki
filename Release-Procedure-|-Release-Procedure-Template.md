本ドキュメントは、`Release Procedure Template` である。github issue template を想定して構成されている。

ただし実際の運用では、スプレッドシート形式の手順資料の利用が想定されている。
スプレッドシート形式の手順資料は、このドキュメントの内容を参考に構成されている。

- See: [リリース手順スプレッドシート](https://github.com/arayabrain/araya-optinist/wiki/Release-Procedure-Manual#52-%E3%83%AA%E3%83%AA%E3%83%BC%E3%82%B9%E6%89%8B%E9%A0%86%E3%82%B9%E3%83%97%E3%83%AC%E3%83%83%E3%83%89%E3%82%B7%E3%83%BC%E3%83%88release-procedure)

---

```
---
name: Release Procedure (Detail)
about: リリース作業の詳細手順とチェックリスト
title: "[Release Procedure] vX.Y.Z リリース手順"
labels: release, release-procedure
assignees: ''
---
```

## ヘッダ

| 項目              | 内容                             |
| --------------- | ------------------------------ |
| タイトル            | vX.Y.Z リリース手順                  |
| バージョン           | `vX.Y.Z`                       |
| リリース申請issue     | #                              |
| 対象ブランチ          | `main`                         |
| 対象コミットSHA       | `xxxxxxx`                      |
| 予定実施日時          | YYYY-MM-DD HH:MM (JST) 〜 HH:MM |
| リスクレベル          | Low / Medium / High            |
| 想定総作業時間         | X時間Y分                          |
| 想定ダウンタイム        | あり（X分） / なし                    |
| dev環境テスト結果      | System / Release test cases sheet リンク |
| 本番 Release test cases sheet | リンク（リリース後にQAが記入） |

### 体制

| 役割       | 担当                  |
| -------- | ------------------- |
| リリース担当者  | @username           |
| 承認者      | @username           |
| QA担当者    | @username（本番テスト担当）  |
| オンコール担当者 | @username           |
| 連絡窓口     | Slack #channel-name |

---

## 事前確認チェックリスト（作業開始前）

- [ ] リリース素材の準備が完了している
  - [ ] milestone の 全 Issue/PR が close、develop-main へマージ済み
  - [ ] version file更新済 → [DEPLOYMENT_PROCEDURE.md#release-preparation](https://github.com/arayabrain/araya-optinist/blob/develop-main/infrastructure/documentation/DEPLOYMENT_PROCEDURE.md#release-preparation)
- [ ] テストが完了している
  - [ ] dev環境テスト（System / Release test cases）が完了している
  - [ ] Buffer（不具合対応・再テスト）が完了している
- [ ] リリース申請issueで承認を取得済み
- [ ] 必要な事前告知を実施済み
- [ ] 関係者全員が作業開始時刻を認識している
- [ ] 開始アナウンス済み（Slack等）
- [ ] 監視ダッシュボードを開いている
- [ ] 切り戻し手順を再確認済み
- [ ] 本番 Release test cases sheet が準備済み（QA担当者が確認）

---

## 作業手順

各ステップ完了時に、チェックボックスを更新し、コメントで実績時刻を記録する。

### Step 1: 開始アナウンス

| 項目     | 内容      |
| ------ | ------- |
| 想定作業時間 | 5分      |
| 担当者    | リリース担当者 |

**作業内容:**

- [ ] Slack #channel-name に開始アナウンスを投稿
- [ ] アナウンス文に「開始時刻」「予定完了時刻」「想定影響」を含める

**完了条件:** アナウンス投稿が完了している

---

### Step 2: 事前バックアップ（DBマイグレーション時のみ）

| 項目     | 内容      |
| ------ | ------- |
| 想定作業時間 | 10分     |
| 担当者    | リリース担当者 |

**作業内容:**

- [ ] RDSスナップショット取得を実行
- [ ] スナップショット作成完了を確認
- [ ] スナップショット名/IDを本issueにコメントで記録

**完了条件:** スナップショット作成完了が確認できる

---

### Step 3: tagの作成とpush

| 項目     | 内容      |
| ------ | ------- |
| 想定作業時間 | 5分      |
| 担当者    | リリース担当者 |

**作業内容:**

- [ ] 対象コミットSHAを再確認
- [ ] tagを作成: `git tag -a vX.Y.Z <commit-sha> -m "Release vX.Y.Z"`
- [ ] tagをpush: `git push origin vX.Y.Z`

**完了条件:** GitHub上でtagが確認できる

---

### Step 4: デプロイ実行

| 項目     | 内容      |
| ------ | ------- |
| 想定作業時間 | 15分     |
| 担当者    | リリース担当者 |

**作業内容:**

- [ ] CI/CDパイプラインのデプロイジョブを起動（または対象tagでのデプロイをトリガー）
- [ ] デプロイ進行状況をモニタリング
- [ ] デプロイ完了を確認

**完了条件:** デプロイジョブがsuccessで終了している

---

### Step 5: DBマイグレーション実行（該当時のみ）

| 項目     | 内容      |
| ------ | ------- |
| 想定作業時間 | X分      |
| 担当者    | リリース担当者 |

**作業内容:**

- [ ] マイグレーションコマンドを実行
- [ ] 実行ログを確認し、エラーがないことを確認
- [ ] マイグレーション後のスキーマ状態を確認

**完了条件:** マイグレーションが正常終了し、想定したスキーマ状態になっている

---

### Step 6: 本番 Release test cases (Priority:High) 即時実施

| 項目     | 内容           |
| ------ | ------------ |
| 想定作業時間 | 15〜30分        |
| 担当者    | QA担当者 + リリース担当者 |

本番環境で **Release test cases sheet の Priority:High 項目** を即時実施する。これがリリース継続/切り戻し判断の根拠となる。

**作業内容:**

- [ ] 本番 Release test cases sheet を開く
- [ ] Priority:High の全項目を実施
  - [ ] トップページの表示確認
  - [ ] ログイン動作確認（無料ユーザー）
  - [ ] ログイン動作確認（課金ユーザー）
  - [ ] 主要機能の動作確認
  - [ ] 課金関連フローの動作確認
  - [ ] 主要API のレスポンス確認
- [ ] Priority:High 項目の結果を sheet に記録
- [ ] 重大fail がある場合は切り戻し手順へ移行

**完了条件:** Priority:High 全項目が pass している

---

### Step 7: GitHub Release を正式版に昇格

| 項目     | 内容      |
| ------ | ------- |
| 想定作業時間 | 5分      |
| 担当者    | リリース担当者 |

**作業内容:**

- [ ] pre-releaseチェックを外し、Latest releaseとして公開
- [ ] release notesに最終的な公開日時を反映

**完了条件:** GitHub Releasesで Latest として表示される

Step 6 の Priority:High pass を確認してから実施する。

---

### Step 8: 完了アナウンス

| 項目     | 内容      |
| ------ | ------- |
| 想定作業時間 | 5分      |
| 担当者    | リリース担当者 |

**作業内容:**

- [ ] Slack #channel-name に完了アナウンスを投稿
- [ ] アナウンスにrelease URLを含める
- [ ] 必要に応じて、ユーザー向けにアプリ内通知 / メール / ステータスページを更新

**完了条件:** アナウンス投稿が完了している

---

### Step 9: リリース後監視

| 項目     | 内容                 |
| ------ | ------------------ |
| 想定作業時間 | 30分〜2時間（リスクレベルにより） |
| 担当者    | リリース担当者 + オンコール    |

**監視項目:**

- [ ] エラー率（5xx, 4xx）が平常時範囲内
- [ ] レイテンシが平常時範囲内
- [ ] 課金トランザクションに異常がない
- [ ] ユーザーからの問い合わせ・報告に異常がない

**完了条件:** 監視期間中に切り戻し基準に該当する事象が発生しなかった

---

### Step 10: 本番 Release test cases sheet 残項目を完了

| 項目     | 内容               |
| ------ | ---------------- |
| 想定作業時間 | 約1日（D-0 〜 D+1）   |
| 担当者    | QA担当者            |

Step 6 で Priority:High を完了した後、残りの Priority:Medium / Low 項目を **約1日以内** に完了する。

**作業内容:**

- [ ] Priority:Medium 項目を実施・記録
- [ ] Priority:Low 項目を実施・記録
- [ ] 全項目 pass を sheet 上で確認
- [ ] 軽微 fail がある場合は次パッチ対応として issue に記録
- [ ] 本番 Release test cases sheet のリンクをリリース申請issueの完了報告コメントに貼付

**完了条件:** 本番 Release test cases sheet の全項目が pass している（または fail 対応方針が記録されている）

---

### Step 11: クローズ作業

| 項目     | 内容      |
| ------ | ------- |
| 想定作業時間 | 5分      |
| 担当者    | リリース担当者 |

**作業内容:**

- [ ] Milestoneをcloseする
- [ ] リリース申請issueに完了報告コメントを記載（dev環境テスト結果、本番 Release test cases sheet 結果のリンク含む）
- [ ] Medium / High の場合、承認者の `Release confirmed` コメントを待ち、issueをclose
- [ ] Low の場合、リリース担当者がissueをclose
- [ ] 本手順issue（このissue）をclose

**完了条件:** すべてのissue/Milestoneがcloseされている

---

## 切り戻し手順

### 切り戻し判断基準

リリース後、以下のいずれかが発生した場合は切り戻しを検討する:

- 主要エンドポイントの5xxエラー率が閾値（例: 平常時の3倍）を超過
- 認証・決済・課金フローでの失敗率増加
- データ整合性に関わる異常検知
- 再現可能な深刻な不具合の報告
- **本番 Release test cases (Priority:High) で重大fail**

判断猶予: 異常検知から **30分以内** に切り戻し or 継続調査の判断を行う。
判断者: リリース担当者 + 承認者（連絡が取れない場合はオンコール担当者）。

### 切り戻し実行手順

#### Rollback Step 1: 切り戻し開始アナウンス

- [ ] Slack #channel-name に切り戻し開始を通知
- [ ] 影響範囲とユーザー向け対応の要否を判断

#### Rollback Step 2: アプリケーションの切り戻し

- [ ] 直前バージョン `vX.Y.(Z-1)` のtagを対象にデプロイを再実行
- [ ] デプロイ完了を確認

#### Rollback Step 3: DBの切り戻し（マイグレーションを伴った場合）

**forward-only運用の場合:**

- [ ] アプリ側で旧スキーマに対応できることを確認
- [ ] 必要なら hot-fix パッチリリースで対応する旨を共有

**down migrationを用意していた場合:**

- [ ] down migrationを実行
- [ ] スキーマ状態を確認

**スナップショットからの復元が必要な場合:**

- [ ] 影響範囲（ユーザーが切り戻し以降に書き込んだデータ）を関係者で確認
- [ ] スナップショットからの復元手順を実行
- [ ] データ整合性を確認

#### Rollback Step 4: 動作確認

- [ ] 本番 Release test cases (Priority:High) を再実施し、切り戻し前の状態に戻っていることを確認

#### Rollback Step 5: 切り戻し完了アナウンス

- [ ] Slack #channel-name に切り戻し完了を通知
- [ ] 必要に応じて、ユーザー向けに状況を告知

#### Rollback Step 6: 事後対応

- [ ] 障害analysis用のissueを起票
- [ ] 本リリース申請issueにインシデント発生・切り戻し実施を記録
- [ ] 後日、振り返りミーティングを実施

---

## 作業ログ

作業中の実績はこのissueへのコメントで記録する。記録例:

```
[YYYY-MM-DD HH:MM] Step 1 開始
[YYYY-MM-DD HH:MM] Step 1 完了
[YYYY-MM-DD HH:MM] Step 2 開始 (snapshot ID: rds:xxx-2024-xx-xx)
...
```

---

## 完了確認

- [ ] 全ステップが完了している
- [ ] 本番 Release test cases (Priority:High) が即時pass している
- [ ] 本番 Release test cases sheet の全項目が pass している
- [ ] 監視期間中に問題が発生していない
- [ ] 関連するissue/Milestoneがcloseされている
- [ ] リリース申請issueに完了報告を記載済み

---

## 備考
