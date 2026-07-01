# journalctl

## 用途
systemdログを確認する

---

## よく使うコマンド

### 全ログ
```bash
journalctl
```

### 最新エラー
```bash
journalctl -xe
```

### サービスログ
```bash
journalctl -u sshd
```

### 現在の起動ログ
```bash
journalctl -b
```

### 今日のログ
```bash
journalctl --since today
```

### 直近1時間
```bash
journalctl --since "1 hour ago"
```

### Errorのみ
```bash
journalctl -p err
```

### リアルタイム監視
```bash
journalctl -f
```

---

## 障害調査フロー

```text
systemctl status

        ↓

journalctl -xe

        ↓

journalctl -u <service>

        ↓

journalctl --since today
```

---

## よく使うオプション

|Option|説明|
|------|----|
|-xe|最新エラー|
|-u|サービス指定|
|-b|起動後ログ|
|-p err|Errorのみ|
|-f|リアルタイム監視|

---

## 覚えておくポイント

- systemctl とセットで使う
- RHEL8/9では最重要ログコマンド
- qで終了