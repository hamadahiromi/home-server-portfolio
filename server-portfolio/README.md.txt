# 自宅サーバー構築ポートフォリオ

## 概要
VirtualBox 上の Ubuntu Server に、SSH鍵認証・ファイアウォール・Nginx を構築。

## 環境
- ホスト：Windows 11（またはMac）
- 仮想化：VirtualBox
- ゲスト：Ubuntu Server 24.04 LTS

## 構築内容
- SSH 鍵認証（パスワードログイン禁止、root ログイン禁止）
- ufw による通信制限（SSH・HTTP のみ許可）
- Nginx による Web サーバー構築

## 手順
[docs/01-setup.md](docs/01-setup.md)

## トラブルと解決
[docs/02-troubleshooting.md](docs/02-troubleshooting.md)

## 今後の予定
- VM を複製して 2 台構成にする
- Ansible で構築を自動化する
- Prometheus / Grafana で監視する