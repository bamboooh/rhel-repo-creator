# RHELローカルリポジトリ作成Shellスクリプト

<a id="説明"></a>

インターネットに接続できない RHEL サーバーで、`yum` や `dnf` を使ってパッケージをインストールするためのスクリプトです。ネットワークに接続できる別のサーバーで RPM とリポジトリ情報をまとめ、ISO ファイルとして持ち込みます。

| 作業する場所 | 作業内容 |
|---|---|
| 作成側（オンライン） | リポジトリを同期し、ISO ファイルを作成する |
| 利用側（オフライン） | ISO をマウントし、必要なパッケージをインストールする |

## バージョン別のファイルと作業前の確認

作成側と利用側で RHEL のメジャーバージョンとアーキテクチャをそろえ、該当する行の **スクリプトと設定ファイルを一組** で使います。

| 対象 | 作成側で使うスクリプト | 利用側で使う設定ファイル |
|---|---|---|
| RHEL 7（x86_64） | [createRepositry_rh7.sh](./createRepositry_rh7.sh) | [rhel7_local.repo](./rhel7_local.repo) |
| RHEL 9（x86_64） | [createRepositry_rh9.sh](./createRepositry_rh9.sh) | [rhel9_local.repo](./rhel9_local.repo) |

RHEL 8 での動作は未確認です。以下は **RHEL 9** の例です。RHEL 7 の場合は表のファイル名を使い、利用側のコマンドは `dnf` を `yum` に読み替えてください。操作は root 権限で行います。

<a id="リポジトリ作成前の注意"></a>

### 作成側で確認すること

- Red Hat のサブスクリプションを適用し、必要なリポジトリにアクセスできることを確認します。利用・持ち出しは契約の範囲内で行ってください。
- EPEL は Red Hat の標準リポジトリとは別です。利用する場合は対象バージョン用の `epel-release` を準備します。スクリプトは EPEL も同期するため、利用しない場合は同期対象と設定例の両方を見直してください。
- `/opt/repository` には、ダウンロードした RPM と作成する ISO の両方を保存できる空き容量が必要です。

スクリプトが参照するリポジトリは次のとおりです。契約やサポート期間によっては取得できないものがあります。実行前に `dnf repolist --all` または `yum repolist all` で確認してください。

| 対象 | 同期元のリポジトリ ID |
|---|---|
| RHEL 7 | `rhel-7-server-rpms`、`rhel-7-server-extras-rpms`、`rhel-7-server-dotnet-rpms`、`epel` |
| RHEL 9 | `rhel-9-for-x86_64-baseos-rpms`、`rhel-9-for-x86_64-appstream-rpms`、`codeready-builder-for-rhel-9-x86_64-rpms`、`epel` |

<a id="リポジトリの作成方法"></a>

## 1. オンライン環境で ISO を作成する

<a id="ディレクトリ作成"></a>

<a id="shellを格納する環境のrhelバージョンのみで良い"></a>

### スクリプトを配置する

ダウンロードしたスクリプトがあるディレクトリで、次のコマンドを実行します。

```sh
mkdir -p /opt/repository/log
cp createRepositry_rh9.sh /opt/repository/
cd /opt/repository
```

<a id="実行"></a>

### 同期と ISO 作成を開始する

スクリプトは必要なツールをインストールし、`reposync` で RPM を取得します。その後、`createrepo` でリポジトリ情報を作成し、`mkisofs` で ISO にまとめます。同じ日に再実行すると出力先が重なるため、実行中の処理がないことを確認し、必要な成果物は先に退避してください。

```sh
nohup bash createRepositry_rh9.sh > /opt/repository/log/console.log 2>&1 &
```

処理には数時間かかることがあります。進捗は開始日の日付が付いたログで確認できます。`Ctrl+C` でログの表示だけを終了できます。

```sh
tail -f "/opt/repository/log/$(date +%Y%m%d).log"
```

### 出力を確認して利用側へ転送する

`YYYYMMDD` はスクリプトを開始した日付です。日付をまたいだ場合も開始日のフォルダーを参照してください。

| 内容 | 出力先 |
|---|---|
| 実行ログ | `/opt/repository/log/YYYYMMDD.log` |
| RHEL 7 の ISO | `/opt/repository/YYYYMMDD/reposYYYYMMDD_RHEL7.iso` |
| RHEL 9 の ISO | `/opt/repository/YYYYMMDD/reposYYYYMMDD_RHEL9.iso` |

**ログの「終了」は各コマンドの成功を保証しません。** パッケージ取得、メタデータ作成、ISO 作成の各段階でエラーがないことを確認してください。ISO と、表で選んだ `.repo` ファイルを利用側へ転送します。

<a id="作成したリポジトリの使用方法"></a>

## 2. オフライン環境で ISO を利用する

<a id="リポジトリisoファイルをマウントする"></a>

### ISO を読み取り専用でマウントする

設定ファイルの `baseurl` は `/mnt/repos/` 以下を参照します。`/mnt` がほかの用途で使われていないことを確認し、ISO を転送したディレクトリで実行してください。日付は実際のファイル名に合わせます。

```sh
mount -o loop,ro ./repos20240719_RHEL9.iso /mnt
ls /mnt/repos/
```

仮想マシンの DVD ドライブに ISO を割り当てた場合は、上の `mount` の代わりに `mount -o ro /dev/sr0 /mnt` を使います。デバイス名は環境に合わせてください。

<a id="ローカルリポジトリを適用するスタンドアローン環境にてコンフィグを格納する"></a>

<a id="外部リポジトリを参照させないためにetcyumreposdファイル内全ての記載enabled1enabled0"></a>

### ローカルリポジトリだけを参照する

既存の `/etc/yum.repos.d/` は書き換えません。設定例を専用の空ディレクトリに置き、コマンドを実行するときだけ参照先を切り替えます。以降のコマンドは同じシェルで実行してください。

```sh
repo_dir=$(mktemp -d) && cp ./rhel9_local.repo "$repo_dir/"
```

コピーに失敗したら、次の手順には進まないでください。

> **インストール前に署名設定を確認してください。** 同梱の設定例は `gpgcheck=0` で、RPM の署名検証が無効です。利用する各リポジトリについて、コピーした設定の `gpgcheck` を `1` にし、`gpgkey` に信頼できる配布元の鍵を指定してください。特に EPEL には Red Hat 用とは別の EPEL 用の鍵が必要です。確認できないリポジトリは `enabled=0` にします。

<a id="確認"></a>

### パッケージを検索する

まず一覧に意図したリポジトリだけが表示されることを確認します。次に、必要なパッケージの情報を取得できるか確認します。ここでは `tree` を例にします。

```sh
dnf --setopt=reposdir="$repo_dir" repolist
dnf --setopt=reposdir="$repo_dir" info tree
```

目的のパッケージが見つからない場合は、設定の `baseurl` とマウント先を照合し、対象ディレクトリに `repodata/repomd.xml` があるか確認してください。スクリプトは `--newest-only` で同期するため、古いバージョンが必要な場合は同期条件の見直しが必要です。

<a id="実行-1"></a>

### 必要なパッケージをインストールする

`tree` を目的のパッケージ名に置き換えてください。インストール対象と依存パッケージの一覧を確認してから続行します。システム全体を更新する必要はありません。

```sh
dnf --setopt=reposdir="$repo_dir" install tree
```

### 作業を終える

パッケージ操作が終わったら、`/mnt` の外に移動して ISO をアンマウントします。`--setopt` の指定はコマンドごとに有効なので、既存のリポジトリ設定を元に戻す作業は不要です。

```sh
cd /
umount /mnt
```
