# journalctl確認チートシート

## 1. journalctlとは

`journalctl` は、systemd が管理するログを確認するためのコマンドです。RHEL8/9ではサービス障害、起動失敗、認証失敗、カーネル関連メッセージの一次確認で使用します。

## 2. 全体ログを確認する

```bash
journalctl
```

- 使用場面: 発生時刻が不明で、全体の流れを追いたい場合
- 確認ポイント: 障害発生時刻の前後、`failed`、`error`、`denied`、`timeout`

```text
Jul 01 09:10:01 host systemd[1]: Started Session 12.
Jul 01 09:12:33 host sshd[1234]: Failed password for user
```

## 3. 最近のエラー詳細を確認する

```bash
journalctl -xe
```

- 使用場面: サービス起動失敗や直近エラーの理由をすぐ見たい場合
- 確認ポイント: 失敗したユニット名、終了コード、権限拒否、設定ファイルエラー

```text
sshd.service: Main process exited, code=exited, status=255
sshd.service: Failed with result 'exit-code'.
```

## 4. 特定サービスのログを確認する

```bash
journalctl -u <サービス名>
journalctl -u sshd
journalctl -u firewalld
```

- 使用場面: 対象サービスが分かっている場合
- 確認ポイント: 起動、停止、再起動、設定読み込み失敗、認証失敗

```text
Jul 01 09:20:10 host sshd[1500]: Server listening on 0.0.0.0 port 22.
Jul 01 09:21:02 host sshd[1512]: Failed password for user
```

## 5. 現在の起動以降のログを確認する

```bash
journalctl -b
```

- 使用場面: 再起動後に発生した障害だけを確認したい場合
- 確認ポイント: 起動時の失敗、マウント失敗、サービス起動順序の問題

```text
Jul 01 08:55:01 host kernel: Linux version 5.x
Jul 01 08:56:12 host systemd[1]: Failed to mount /data.
```

## 6. 今日のログだけ確認する

```bash
journalctl --since today
```

- 使用場面: 当日発生した障害の時系列を確認する場合
- 確認ポイント: 障害発生前の変更、再起動、定期処理、ログイン履歴

```text
Jul 01 00:01:01 host crond[900]: Started daily job.
Jul 01 10:03:44 host systemd[1]: firewalld.service stopped.
```

## 7. 最近1時間のログを確認する

```bash
journalctl --since "1 hour ago"
```

- 使用場面: 直近障害の確認でログ量を絞りたい場合
- 確認ポイント: アラート発生時刻の前後、同時刻に出た複数サービスのエラー

```text
Jul 01 10:20:11 host sshd[2001]: Connection closed by user
Jul 01 10:22:08 host kernel: device eth0 entered disabled state
```

## 8. Errorレベルだけ確認する

```bash
journalctl -p err
```

- 使用場面: 大量ログから重要エラーだけを抽出したい場合
- 確認ポイント: `Failed`、`I/O error`、`No space left`、`Permission denied`

```text
Jul 01 10:30:01 host systemd[1]: Failed to start OpenSSH server daemon.
Jul 01 10:31:15 host kernel: XFS error detected.
```

## 9. 実際の障害対応順序

```text
systemctl status <サービス名>
↓
journalctl -xe
↓
journalctl -u <サービス名>
↓
journalctl --since "1 hour ago"
↓
journalctl -p err
```

- まず `systemctl status` でサービス状態を確認する
- 次に `journalctl -xe` で直近の失敗理由を確認する
- 対象サービスが分かったら `journalctl -u` で詳細を追う
- 時刻が分かる場合は `--since` で範囲を絞る
- 重要エラーだけ見たい場合は `-p err` を使う
