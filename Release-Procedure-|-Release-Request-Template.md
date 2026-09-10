```
---
name: Release Request
about: Issue for release request and approval
title: "[Release] vX.Y.Z release request"
labels: release
assignees: ''
---
```

## リリース内容

### 概要

| 項目 | 内容 |
| --- | --- |
| バージョン | `vX.Y.Z` |
| リリース内容（GitHub Release） | {URL} |
| リリース種別 | {MAJOR / MINOR / PATCH} |
| リスクレベル | {Low / Medium / High} |
| 予定実施日時 | {YYYY-MM-DD HH:MM (JST) 〜 HH:MM} |
| リリース担当者 | @username |
| リリース作業支援者 | @username |
| 承認者 | @username |
| QA担当者 | @username |
| オンコール担当者 | @username |

### リリース対象

| 項目 | 内容 |
| --- | --- |
| 対象コミットSHA | `xxxxxxx`（短縮形）/ `xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx`（フル） |
| 付与するversion tag | `vX.Y.Z` |

### 関連リンク

- [ ] Milestone: {URL}
- [ ] リリース手順（スプレッドシート）: {該当シートのURL}
- [ ] テスト結果: {URL またはissue/コメントへのリンク}
- [ ] メンテナンス告知（必要時）: {告知ページURL or メール通知}

### 影響範囲

#### 変更概要

{主要な変更点を簡潔に記載}

#### ユーザーへの影響

- [ ] 無料ユーザーへの影響: {あり / なし}
  - 影響内容: 
- [ ] 課金ユーザーへの影響: {あり / なし}
  - 影響内容: 
- [ ] Breaking change: {あり / なし}
  - 内容: 
- [ ] 想定ダウンタイム: {あり（X分） / なし}

#### 技術的影響

- [ ] DBマイグレーション: {あり / なし}
  - 内容: 
  - 切り戻し方針: {forward-only / down migrationあり}
- [ ] インフラ変更（AWS設定、IAM、シークレット等）: {あり / なし}
  - 内容: 
- [ ] 外部依存サービスへの影響: {あり / なし}
  - 内容: 
- [ ] 環境変数・設定ファイルの変更: {あり / なし}
  - 内容: 

### 事前告知

- [ ] 告知: {必要 / 不要}
- 告知済み日時: {YYYY-MM-DD HH:MM}
- 告知チャネル: {アプリ内通知 / メール / ステータスページ / Slack}
- 告知内容へのリンク: 

---

## ステータス

- [ ] 申請
- [ ] 承認
- [ ] リリース実施中
- [ ] リリース完了・成功判定済み
- [ ] クローズ

---

## リリース承認（承認者による確認）

### 承認チェックリスト

#### リリース内容

- [ ] GitHub Release（pre-release）のrelease notesが妥当である
- [ ] ユーザー影響のあるchangeが明示されている
- [ ] 課金/無料ユーザーで影響が異なる場合、区別されている

#### リリース手順

- [ ] 各ステップ、所要時間、担当者が明記されている
- [ ] 切り戻し手順が記載されている
- [ ] 切り戻し判断基準が明確である

#### Milestone

- [ ] 紐づく全issue/PRがclose済みである
- [ ] 紐づくPRが対象ブランチにマージ済みである
- [ ] 対象ブランチに意図しないコミットが混入していない

#### 対象ブランチ/コミットSHA/version tag

- [ ] version fileが更新されている
  - [pyproject.toml](https://github.com/arayabrain/araya-optinist/blob/develop-main/pyproject.toml) (`version = "x.x.x"`)
- [ ] 対象コミットSHAが明示されている
- [ ] pre-releaseのコミットSHAと一致している
- [ ] version tag名がバージョニングルールに沿っている

#### テスト結果

- [ ] ステージングでのテストが完了している
- [ ] テスト対象のコミットSHAがリリース対象と一致している
- [ ] 主要ユースケース（認証、課金、主要API）のpassが確認できる
- [ ] DBマイグレーションがある場合、ステージングで実行確認済み

#### 運用準備

- [ ] リスクレベルの評価が妥当である
- [ ] 必要な事前告知が実施済みである
- [ ] 作業日時・担当者が確定している
- [ ] 切り戻し手順がステージングで検証済み（High リスク時）

---

### 承認

- [ ] 承認者による承認: @username
- 承認日時: {YYYY-MM-DD HH:MM}

> 承認はこのissueへのコメントで `Approved` と記載することで行う。

---

## Close条件

このissueは以下の条件をすべて満たした場合にcloseする。

- [ ] リリース作業が完了し、成功判定基準を満たしている（スモークテストpass、エラー率・メトリクス正常）
- [ ] pre-release が正式 release に昇格済み
- [ ] リリース担当者が完了報告コメントを記載済み
- [ ] **Medium / High リスクの場合**: 承認者が完了確認を行い `Release confirmed` コメントを記載済み

| リスクレベル | closeの実行者 |
| --- | --- |
| Low | リリース担当者 |
| Medium / High | 承認者 |

---

## 備考

{特記事項があれば記載}
