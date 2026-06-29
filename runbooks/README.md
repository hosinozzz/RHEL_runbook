# Runbook100件目次

RHEL8/9の実運用で発生しやすい障害を、1障害1ファイルで管理するための目次です。各RunbookはA5サイズ1ページに収め、標準構成に従って作成します。

## 起動、停止

| 番号 | ファイル | 障害名 |
|---:|---|---|
| 001 | `boot/001-boot-failure.md` | OSが起動しない |
| 002 | `boot/002-emergency-mode.md` | emergency modeで停止する |
| 003 | `boot/003-rescue-mode.md` | rescue modeで起動する |
| 004 | `boot/004-grub-menu-only.md` | GRUBメニューから進まない |
| 005 | `boot/005-kernel-panic-on-boot.md` | 起動時にカーネルパニックが発生する |
| 006 | `boot/006-initramfs-failure.md` | initramfs読み込みに失敗する |
| 007 | `boot/007-fstab-mount-failure.md` | fstab不整合で起動が停止する |
| 008 | `boot/008-shutdown-hang.md` | シャットダウンが完了しない |

## systemd、サービス

| 番号 | ファイル | 障害名 |
|---:|---|---|
| 009 | `service/009-systemd-service-failed.md` | systemdサービスがfailedになる |
| 010 | `service/010-service-restart-loop.md` | サービスが再起動を繰り返す |
| 011 | `service/011-service-timeout.md` | サービス起動がタイムアウトする |
| 012 | `service/012-daemon-not-listening.md` | デーモンが待受ポートを開かない |
| 013 | `service/013-journald-disk-pressure.md` | journaldログ肥大で容量を圧迫する |
| 014 | `service/014-rsyslog-stopped.md` | rsyslogが停止してログ転送されない |
| 015 | `service/015-crond-stopped.md` | crond停止で定期処理が動かない |
| 016 | `service/016-sshd-login-failure.md` | sshd障害でログインできない |

## CPU、性能

| 番号 | ファイル | 障害名 |
|---:|---|---|
| 017 | `cpu/017-high-cpu-usage.md` | CPU使用率が高い |
| 018 | `cpu/018-high-load-average.md` | ロードアベレージが高い |
| 019 | `cpu/019-high-iowait.md` | iowaitが高い |
| 020 | `cpu/020-high-steal-time.md` | steal timeが高い |
| 021 | `cpu/021-runaway-process.md` | 特定プロセスがCPUを占有する |
| 022 | `cpu/022-high-interrupts.md` | 割り込み処理が増加する |
| 023 | `cpu/023-cpu-throttling.md` | CPUスロットリングが発生する |
| 024 | `cpu/024-performance-degradation-after-patch.md` | パッチ適用後に性能劣化する |

## メモリ

| 番号 | ファイル | 障害名 |
|---:|---|---|
| 025 | `memory/025-low-free-memory.md` | 空きメモリが少ない |
| 026 | `memory/026-oom-killer-detected.md` | OOM Killerが発生する |
| 027 | `memory/027-high-swap-usage.md` | swap使用量が高い |
| 028 | `memory/028-memory-leak-suspected.md` | メモリリークが疑われる |
| 029 | `memory/029-page-allocation-failure.md` | page allocation failureが出る |
| 030 | `memory/030-slab-memory-growth.md` | slabメモリが増加する |
| 031 | `memory/031-hugepages-shortage.md` | HugePages不足が発生する |
| 032 | `memory/032-cgroup-memory-limit-hit.md` | cgroupメモリ制限に到達する |

## ディスク、入出力

| 番号 | ファイル | 障害名 |
|---:|---|---|
| 033 | `disk/033-root-filesystem-full.md` | rootファイルシステムが満杯になる |
| 034 | `disk/034-var-filesystem-full.md` | var領域が満杯になる |
| 035 | `disk/035-inode-exhaustion.md` | inodeが枯渇する |
| 036 | `disk/036-high-disk-io.md` | ディスク入出力が高い |
| 037 | `disk/037-disk-read-only.md` | ディスクが読み取り専用になる |
| 038 | `disk/038-disk-error-detected.md` | ディスクエラーを検知する |
| 039 | `disk/039-smart-error.md` | SMARTエラーが発生する |
| 040 | `disk/040-partition-table-issue.md` | パーティション情報に異常がある |

## ファイルシステム

| 番号 | ファイル | 障害名 |
|---:|---|---|
| 041 | `filesystem/041-xfs-mount-failure.md` | XFSがマウントできない |
| 042 | `filesystem/042-filesystem-corruption.md` | ファイルシステム破損が疑われる |
| 043 | `filesystem/043-permission-denied.md` | 権限不整合でアクセスできない |
| 044 | `filesystem/044-file-owned-by-wrong-user.md` | 所有者不整合で処理に失敗する |
| 045 | `filesystem/045-large-deleted-file-open.md` | 削除済みファイルが容量を保持する |
| 046 | `filesystem/046-mount-option-mismatch.md` | マウントオプション不整合がある |
| 047 | `filesystem/047-tmp-full.md` | tmp領域が満杯になる |
| 048 | `filesystem/048-read-write-remount-needed.md` | 読み取り専用から再マウントが必要になる |

## ネットワーク

| 番号 | ファイル | 障害名 |
|---:|---|---|
| 049 | `network/049-network-link-down.md` | ネットワークリンクがdownになる |
| 050 | `network/050-ip-address-missing.md` | IPアドレスが付与されない |
| 051 | `network/051-default-gateway-unreachable.md` | デフォルトゲートウェイに到達できない |
| 052 | `network/052-dns-resolution-failure.md` | 名前解決に失敗する |
| 053 | `network/053-networkmanager-profile-error.md` | NetworkManagerプロファイルに異常がある |
| 054 | `network/054-packet-loss.md` | パケットロスが発生する |
| 055 | `network/055-port-unreachable.md` | 対象ポートに接続できない |
| 056 | `network/056-routing-table-error.md` | 経路情報が不正になる |
| 057 | `network/057-firewalld-blocking.md` | firewalldで通信が遮断される |
| 058 | `network/058-bonding-failure.md` | bondingで片系または両系障害が発生する |
| 059 | `network/059-vlan-communication-failure.md` | VLAN通信ができない |
| 060 | `network/060-mtu-mismatch.md` | MTU不一致で通信が不安定になる |

## ストレージ

| 番号 | ファイル | 障害名 |
|---:|---|---|
| 061 | `storage/061-lvm-volume-full.md` | LVM論理ボリュームが満杯になる |
| 062 | `storage/062-volume-group-no-free-space.md` | ボリュームグループの空きがない |
| 063 | `storage/063-lvm-activation-failure.md` | LVMが有効化できない |
| 064 | `storage/064-multipath-path-failure.md` | multipathの片系パスが障害になる |
| 065 | `storage/065-multipath-all-paths-down.md` | multipathの全パスが停止する |
| 066 | `storage/066-iscsi-session-down.md` | iSCSIセッションが切断される |
| 067 | `storage/067-nfs-mount-hang.md` | NFSマウントがハングする |
| 068 | `storage/068-nfs-stale-file-handle.md` | NFSでstale file handleが発生する |

## セキュリティ、認証

| 番号 | ファイル | 障害名 |
|---:|---|---|
| 069 | `security/069-selinux-denial.md` | SELinux拒否で処理に失敗する |
| 070 | `security/070-user-login-failure.md` | ユーザがログインできない |
| 071 | `security/071-sudo-failure.md` | sudo実行に失敗する |
| 072 | `security/072-account-locked.md` | アカウントがロックされる |
| 073 | `security/073-password-expired.md` | パスワード期限切れで認証できない |
| 074 | `security/074-sssd-failure.md` | sssd障害で外部認証できない |
| 075 | `security/075-certificate-expired.md` | 証明書期限切れで通信できない |
| 076 | `security/076-audit-log-full.md` | auditログ肥大で問題が発生する |

## パッケージ、更新

| 番号 | ファイル | 障害名 |
|---:|---|---|
| 077 | `package/077-dnf-update-failure.md` | dnf updateに失敗する |
| 078 | `package/078-repository-unreachable.md` | リポジトリに接続できない |
| 079 | `package/079-package-dependency-conflict.md` | パッケージ依存関係が衝突する |
| 080 | `package/080-rpm-database-corruption.md` | rpmデータベース破損が疑われる |
| 081 | `package/081-kernel-update-boot-issue.md` | カーネル更新後に起動問題が発生する |
| 082 | `package/082-dnf-lock-held.md` | dnfロックで更新できない |

## プロセス、ジョブ

| 番号 | ファイル | 障害名 |
|---:|---|---|
| 083 | `process/083-zombie-process-growth.md` | ゾンビプロセスが増加する |
| 084 | `process/084-too-many-open-files.md` | open files上限に到達する |
| 085 | `process/085-process-limit-hit.md` | プロセス数上限に到達する |
| 086 | `process/086-cron-job-failure.md` | cronジョブが失敗する |
| 087 | `process/087-long-running-job.md` | バッチ処理が長時間終了しない |
| 088 | `process/088-defunct-session.md` | 不要なログインセッションが残る |

## カーネル、ログ

| 番号 | ファイル | 障害名 |
|---:|---|---|
| 089 | `kernel/089-kernel-panic-running.md` | 稼働中にカーネルパニックが発生する |
| 090 | `kernel/090-soft-lockup.md` | soft lockupを検知する |
| 091 | `kernel/091-hung-task.md` | hung taskを検知する |
| 092 | `kernel/092-kdump-not-created.md` | kdumpが取得されない |
| 093 | `kernel/093-module-load-failure.md` | カーネルモジュール読み込みに失敗する |
| 094 | `kernel/094-dmesg-error-spike.md` | dmesgにエラーが急増する |

## 時刻、仮想化

| 番号 | ファイル | 障害名 |
|---:|---|---|
| 095 | `time/095-chrony-sync-failure.md` | chronyで時刻同期できない |
| 096 | `time/096-time-drift.md` | 時刻ずれが発生する |
| 097 | `time/097-timezone-misconfiguration.md` | タイムゾーン設定が誤っている |
| 098 | `virtualization/098-vm-tools-not-running.md` | 仮想化エージェントが停止する |
| 099 | `virtualization/099-cloud-init-failure.md` | cloud-initが失敗する |
| 100 | `virtualization/100-guest-disk-resize-not-reflected.md` | ゲストOSでディスク拡張が反映されない |
