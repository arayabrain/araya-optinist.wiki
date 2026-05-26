## araya-optinist repository branch 構成

| branch役割                                     | branch名          | 備考  |
| ---------------------------------------------- | ----------------- | ---- |
| メインbranch                                   | main              | - 最新リリースバージョンに対応するbranch |
| 直近開発用branch                               | develop-main      | - 直近のリリース対象を含む開発用branch |
| 将来開発用branch                               | future            | - `develop-main` より以降のリリース対象を含む開発用branch<br />- 各pull requestから `future` へのmergeは、それぞれのリリースバージョンが確定するまでは、mergeを保留する<br />- リリースバージョンが明確な場合は、 `future/{version}` というbranch名も利用可能 |
| 旧バージョン（更新終了）のメンテナンス用branch | support/{version} | - `support/v0` (2026-5) … barebone-studio 2系 (python 3.9) との互換バージョン、closed |

#### branch 階層

```
main
+- develop-main
   +- future
   +- future/{version}

support/{version}
```

## 関連情報

- [barebone-studio Branch Management Rules](https://github.com/arayabrain/barebone-studio/wiki/(Draft)-Branch-Management-Rules)

### 検討資料

- branch 運用案 AI Review
  - Q)
    - [`git_repo_report_(asking).md`](https://github.com/user-attachments/files/26050526/git_repo_report_.asking.md)
  - A)
    - [`git_repo_report_(gemini).md`](https://github.com/user-attachments/files/26050530/git_repo_report_.gemini.md)
    - [`git_repo_report_(gpt).md`](https://github.com/user-attachments/files/26050531/git_repo_report_.gpt.md)
    - [`git_repo_report_(claude).md`](https://github.com/user-attachments/files/26050532/git_repo_report_.claude.md)
