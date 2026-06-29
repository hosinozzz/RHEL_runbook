# GitHubプロジェクト構成

## 基本方針

このプロジェクトは、RHEL8/9の障害対応RunbookをMarkdownで管理する。GitHub上ではレビュー、履歴管理、検索性を重視し、現場利用ではA5サイズ1ページで印刷または端末表示できることを重視する。

## ディレクトリ設計

| パス | 役割 |
|---|---|
| `README.md` | プロジェクトの目的、全体構成、運用ルール |
| `docs/` | 執筆ルール、レビュー観点、GitHub運用ルール |
| `runbooks/` | 障害対応Runbook本体 |
| `runbooks/00-template.md` | Runbook作成用テンプレート |
| `runbooks/boot/` | 起動、停止、ランレベル、ブートローダ関連 |
| `runbooks/cpu/` | CPU高負荷、ロードアベレージ、割り込み関連 |
| `runbooks/disk/` | ディスク、入出力、容量、パーティション関連 |
| `runbooks/filesystem/` | ファイルシステム、マウント、権限関連 |
| `runbooks/kernel/` | カーネル、ログ、クラッシュ、モジュール関連 |
| `runbooks/memory/` | メモリ、スワップ、OOM関連 |
| `runbooks/network/` | ネットワーク、名前解決、経路、接続性関連 |
| `runbooks/package/` | パッケージ、リポジトリ、更新関連 |
| `runbooks/process/` | プロセス、ジョブ、ログインセッション関連 |
| `runbooks/security/` | SELinux、認証、証明書、監査関連 |
| `runbooks/service/` | systemd、主要サービス、ログ関連 |
| `runbooks/storage/` | LVM、multipath、NFS、iSCSI関連 |
| `runbooks/time/` | 時刻同期、タイムゾーン、証明書時刻関連 |
| `runbooks/virtualization/` | 仮想環境、ゲスト、クラウド初期化関連 |
| `reports/` | 障害報告、一次報告、恒久対策報告の雛形 |

## ファイル命名規則

```text
runbooks/<カテゴリ>/<3桁連番>-<短い障害名>.md
```

例:

```text
runbooks/network/001-default-gateway-unreachable.md
runbooks/memory/001-oom-killer-detected.md
runbooks/service/001-systemd-service-failed.md
```

## GitHub運用

- 変更はプルリクエストでレビューする
- 実障害で使ったRunbookは、事後に必ず改善点を反映する
- コマンドの危険度、前提条件、対象RHELバージョンをレビュー観点に含める
- 重要な変更はタグまたはリリースで版管理する
- 現場配布版を作る場合は、リリース単位でPDF化する

## 推奨ラベル

| ラベル | 用途 |
|---|---|
| `新規Runbook` | 新しい障害対応手順の追加 |
| `改善` | 既存Runbookの改善 |
| `実障害反映` | 実際の障害対応結果からの更新 |
| `要検証` | 検証環境での確認が必要 |
| `危険操作あり` | 停止、削除、再起動、切替を含む |
| `RHEL8` | RHEL8固有の注意あり |
| `RHEL9` | RHEL9固有の注意あり |

## レビュー観点

- A5サイズ1ページに収まるか
- 初動で必要な確認コマンドが不足していないか
- 一次対応と復旧手順が分離されているか
- 破壊的操作に確認条件があるか
- エスカレーション条件が具体的か
- 報告例がそのまま一次報告に使えるか
- 再発防止ポイントが運用改善につながるか
