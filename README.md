# RHEL障害対応Runbook

RHEL8/9の実運用で現場へ持参できる、A5サイズ1ページ前提の障害対応Runbookを管理するGitHubプロジェクトです。

## 目的

- 障害発生時に、初動確認、一次対応、復旧判断、報告までを短時間で実行できるようにする
- 1障害につき1ファイルで管理し、差分レビューと継続改善をしやすくする
- RHEL8/9の標準機能、標準コマンド、一般的な企業運用を前提にする
- 印刷または端末表示で読める、A5サイズ1ページの密度に収める

## 全体構成

```text
.
├── README.md
├── docs
│   ├── github-project-structure.md
│   └── runbook-writing-rules.md
├── runbooks
│   ├── README.md
│   ├── 00-template.md
│   ├── boot
│   ├── cpu
│   ├── disk
│   ├── filesystem
│   ├── kernel
│   ├── memory
│   ├── network
│   ├── package
│   ├── process
│   ├── security
│   ├── service
│   ├── storage
│   ├── time
│   └── virtualization
└── reports
    └── incident-report-template.md
```

## Runbook標準構成

各Runbookは次の構成で統一します。

1. 障害概要
2. 症状
3. 原因候補
4. 確認コマンド
5. 一次対応
6. 復旧手順
7. エスカレーション条件
8. 報告例
9. 再発防止ポイント

## 運用ルール

- 1障害につき1ファイルとする
- ファイル名は `カテゴリ/連番-障害名.md` とする
- 本文は日本語のみで記述する
- 対象はRHEL8/9とする
- 破壊的操作は、事前確認、影響範囲、戻し手順を必ず書く
- コマンドは原則として読み取り系、状態確認系、影響の小さい一次対応を優先する
- A5サイズ1ページに収めるため、冗長な説明より現場判断に必要な情報を優先する

## 目次

Runbook100件の目次は [runbooks/README.md](runbooks/README.md) を参照してください。
