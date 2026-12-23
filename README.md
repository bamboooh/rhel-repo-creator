# RHELローカルリポジトリ作成Shellスクリプト

---

## 説明
RHEL（Red Hat Enterprise Linux）のOSS（オープンソースソフトウェア）パッケージをローカル環境にインストールするためのリポジトリを作成するShellスクリプト

1. インターネットアクセスが可能なRHELでリポジトリ(ISOファイル)を作成
2. スタンドアローンの環境にリポジトリを転送
3. インストール用コマンド(yum/dnf)でインストール実施

---

## リポジトリ作成前の注意
- root権限で実施すること
- 公式のリポジトリが参照できるようにサブスクリプションを適用すること
- 公式のepelリポジトリより「epel-release.noarch」をインストールすること

---

## リポジトリの作成方法

---

### ディレクトリ作成
```sh
　mkdir /opt/repository/log
```

---

### shellを格納する　※環境のRHELバージョンのみで良い
　/opt/repository/createRepositry_rh7.sh
  - RHEL7以前 
  - 実行時間目安：約3時間
 
　/opt/repository/createRepositry_rh9.sh
  - RHEL9以降(検証していないがRHEL8もおそらく可)
  - 実行時間目安：約2時間半
    
---
 
### 実行
```sh
　cd /opt/repository
```
```sh
　nohup sh createRepositry_rh[x].sh &
```

---

## 作成したリポジトリの使用方法：

---

### ローカルリポジトリを適用するスタンドアローン環境にてコンフィグを格納する
 /etc/yum.repos.d/rhel[x]_local.repo

---
 
### 外部リポジトリを参照させないために/etc/yum.repos.d/*ファイル内全ての記載「enabled=1」→「enabled=0」
```sh
sed -i 's/enabled=1/enabled=0/g' /etc/yum.repos.d/*
```

---

### リポジトリ(ISOファイル)をマウントする
```sh
　mount /dev/sr0 /mnt
```
---

### 確認
```sh
　yum repolist
```

---

### 実行
```sh
　yum update
```

---
以上


## バージョン別のファイルと作業前の確認

| 対象 | 作成スクリプト | 設定例 |
|---|---|---|
| RHEL 7 | [createRepositry_rh7.sh](./createRepositry_rh7.sh) | [rhel7_local.repo](./rhel7_local.repo) |
| RHEL 9 | [createRepositry_rh9.sh](./createRepositry_rh9.sh) | [rhel9_local.repo](./rhel9_local.repo) |

`[x]` はバージョン番号の置き換え箇所です。RHEL 8 での動作は未確認です。契約・サポート状況と配布条件を確認してください。

既存設定の一括置換は対象外のリポジトリまで無効にする可能性があります。先に設定を退避し、ローカル設定のリポジトリID、マウント先、参照先を照合してください。まず検証環境で、設定ファイルを変更せずに対象だけを確認できます。

```sh
# LOCAL_ID を設定ファイルの角括弧内の実際のIDに置き換える
# RHEL 7
yum --disablerepo='*' --enablerepo='LOCAL_ID' repolist
# RHEL 9
dnf --disablerepo='*' --enablerepo='LOCAL_ID' repolist
```

一覧の確認だけなら `yum update` は不要です。更新は影響範囲と復旧手順を確認した上で別途実施してください。
