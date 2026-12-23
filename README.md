# RHELローカルリポジトリ作成Shellスクリプト

<a id="説明"></a>

インターネットに接続できない RHEL サーバーで、`dnf` や `yum` を使ってパッケージをインストール・更新するためのスクリプトです。外部に接続できる RHEL で RPM とメタデータを ISO にまとめ、内部環境に持ち込みます。

**ISO の作成手順は共通です。** [手順 1](#build-iso) の後、内部環境に合わせて A または B を選びます。

| 利用方法 | ISO をマウントする場所 | 利用側の `.repo` の参照先 |
|---|---|---|
| [A. 各サーバーで直接利用](#local-iso) | 利用する各サーバー | `file:///mnt/repos/…` |
| [B. 内部ネットワークで HTTP 配信](#http-iso) | `httpd` を導入したリポジトリサーバー 1 台 | `http://repo.example.internal/rhel9/repos/…` |

B では、利用側に ISO をコピーする必要はありません。各サーバーは内部のリポジトリサーバーから、メタデータと必要な RPM だけを取得します。

## バージョン別のファイルと作業前の確認

作成側と利用側で RHEL のメジャーバージョンとアーキテクチャをそろえ、対象に合ったスクリプトを選びます。同梱の `.repo` は A 用です。B では後述の HTTP 用設定を使います。

| 対象 | 作成側で使うスクリプト | A で使う設定ファイル |
|---|---|---|
| RHEL 7（x86_64） | [createRepositry_rh7.sh](./createRepositry_rh7.sh) | [rhel7_local.repo](./rhel7_local.repo) |
| RHEL 9（x86_64） | [createRepositry_rh9.sh](./createRepositry_rh9.sh) | [rhel9_local.repo](./rhel9_local.repo) |

RHEL 8 での動作は未確認です。以下は **RHEL 9** の例です。A を RHEL 7 で使う場合は表のファイル名を使い、利用側のコマンドは `dnf` を `yum` に読み替えてください。B の設定例は RHEL 9 専用です。操作は root 権限で行います。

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

<a id="build-iso"></a>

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

**ログの「終了」は各コマンドの成功を保証しません。** パッケージ取得、メタデータ作成、ISO 作成の各段階でエラーがないことを確認してください。A では ISO と同梱の `.repo` を各サーバーへ、B では ISO だけを内部のリポジトリサーバーへ転送します。

<a id="作成したリポジトリの使用方法"></a>

<a id="2-オフライン環境で-iso-を利用する"></a>

<a id="local-iso"></a>

## 2A. 各サーバーで ISO を直接利用する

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

`tree` を目的のパッケージ名に置き換えてください。インストール対象と依存パッケージの一覧を確認してから続行します。インストール済みのパッケージを更新する場合は `install` を `update` に置き換えます。

```sh
dnf --setopt=reposdir="$repo_dir" install tree
```

### 作業を終える

パッケージ操作が終わったら、`/mnt` の外に移動して ISO をアンマウントします。`--setopt` の指定はコマンドごとに有効なので、既存のリポジトリ設定を元に戻す作業は不要です。

```sh
cd /
umount /mnt
```

<a id="http-iso"></a>

## 2B. 内部のリポジトリサーバーから HTTP で配信する

```text
外部に接続できる RHEL ── ISO を作成・搬入 ──▶ 内部の RHEL（httpd）
                                               │ ISO を 1 回マウント
                                               ├── HTTP ──▶ RHEL 9 サーバー A
                                               └── HTTP ──▶ RHEL 9 サーバー B
```

ここでは、内部の RHEL に Apache HTTP Server（`httpd`）がインストール済みで、ドキュメントルートが `/var/www/html` の場合を例にします。`repo.example.internal` は利用側から名前解決できる実際のホスト名に、`192.0.2.0/24` は許可する内部ネットワークに置き換えてください。

> **公開範囲を先に制限してください。** 契約上利用できる端末だけに配信し、インターネットには公開しません。ファイアウォールでも接続元を限定してください。HTTP では通信相手やメタデータの真正性を確認できないため、信頼できる閉域網を前提とします。それ以外では証明書を検証できる HTTPS を使用してください。

### 配信側：アクセスできる端末を限定する

専用の空ディレクトリ `/var/www/html/rhel9` を用意し、次の内容を `/etc/httpd/conf.d/rhel9-repo.conf` に保存します。既存サイトの設定やマウント先と重複しないことを確認してください。

```apache
<Directory "/var/www/html/rhel9">
    Options None
    AllowOverride None
    Require ip 192.0.2.0/24
</Directory>
```

```sh
mkdir -p /var/www/html/rhel9
httpd -t
```

`Syntax OK` を確認してから、稼働中なら `systemctl reload httpd`、停止中なら `systemctl start httpd` を実行します。設定の反映に失敗した場合は ISO をマウントしないでください。

### 配信側：ISO を読み取り専用でマウントする

ISO ファイル自体はドキュメントルートの外に保管します。例では `/opt/repository/repos20240719_RHEL9.iso` に転送しています。ファイル名は実際のものに置き換えてください。次は SELinux が有効な RHEL 9 の例です。ISO 内のファイルを `httpd` が読み取れるよう、マウント時にコンテキストを指定します。

```sh
mount -o loop,ro,nosuid,nodev,noexec,context=system_u:object_r:httpd_sys_content_t:s0 \
  /opt/repository/repos20240719_RHEL9.iso /var/www/html/rhel9
findmnt /var/www/html/rhel9
ls /var/www/html/rhel9/repos/*/repodata/repomd.xml
```

**`baseurl` には ISO ファイルの URL ではなく、`repodata/` があるディレクトリの URL を指定します。** 例えば BaseOS の場合、次の 3 つが対応します。

| 場所 | パスまたは URL |
|---|---|
| ISO 内 | `repos/rhel-9-for-x86_64-baseos-rpms/` |
| 配信側 | `/var/www/html/rhel9/repos/rhel-9-for-x86_64-baseos-rpms/` |
| 利用側の `baseurl` | `http://repo.example.internal/rhel9/repos/rhel-9-for-x86_64-baseos-rpms/` |

### 利用側：HTTP でメタデータを取得できるか確認する

ここからは **利用側の各 RHEL 9 サーバー** で実行します。ISO のマウントは不要です。BaseOS と AppStream の両方で、XML の先頭に `repomd` 要素があることを確認します。

```sh
curl -fsS http://repo.example.internal/rhel9/repos/rhel-9-for-x86_64-baseos-rpms/repodata/repomd.xml | sed -n '1,3p'
curl -fsS http://repo.example.internal/rhel9/repos/rhel-9-for-x86_64-appstream-rpms/repodata/repomd.xml | sed -n '1,3p'
```

ディレクトリ一覧は無効なので、一覧が表示されなくても問題ありません。**XML ファイルへのアクセス**が `403` なら許可した接続元、読み取り権限、`ls -Z` で SELinux のラベルを確認します。`404` ならマウント状態と URL の `repos/` 以下を照合します。

### 利用側：HTTP 用のリポジトリを登録する

既存の設定と混ざらないように、専用ディレクトリを作ります。

```sh
mkdir -p /etc/yum.repos.d/internal-rhel9
```

次の内容を `/etc/yum.repos.d/internal-rhel9/rhel9_http.repo` に保存します。Red Hat の署名鍵が利用側の指定パスにあることを確認してください。

```ini
[internal-rhel9-baseos]
name=RHEL 9 BaseOS (internal HTTP)
baseurl=http://repo.example.internal/rhel9/repos/rhel-9-for-x86_64-baseos-rpms/
enabled=1
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-redhat-release

[internal-rhel9-appstream]
name=RHEL 9 AppStream (internal HTTP)
baseurl=http://repo.example.internal/rhel9/repos/rhel-9-for-x86_64-appstream-rpms/
enabled=1
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-redhat-release
```

CodeReady Builder や EPEL が必要な場合は、ISO 内の該当ディレクトリに合わせて別のセクションを追加します。EPEL には信頼できる EPEL 9 の署名鍵を使います。

### 利用側：配信元を確認して更新する

以下は同じ Bash セッションで実行します。`--repo` で参照先を限定し、`--refresh` でキャッシュではなく配信中のメタデータを確認します。

```bash
opts=(--setopt=reposdir=/etc/yum.repos.d/internal-rhel9 --repo=internal-rhel9-baseos --repo=internal-rhel9-appstream)
dnf "${opts[@]}" repolist
dnf "${opts[@]}" --refresh makecache
dnf "${opts[@]}" check-update
```

`repolist` に上記の 2 件が表示され、`makecache` が成功することを確認します。`check-update` の終了コードは `100` が更新候補あり、`0` が候補なし、`1` がエラーです。更新できるのは ISO に収録されたバージョンまでです。

例えば `tree` だけを更新する場合は、次のように指定します。対象パッケージと依存関係を確認してから続行してください。

```bash
dnf "${opts[@]}" upgrade tree
```

全体を更新する場合は、事前に影響範囲と復旧手順を確認してから `dnf "${opts[@]}" upgrade` を実行します。リポジトリを追加した場合は `opts` にもその ID を `--repo=` で追加してください。

### 配信側：新しい ISO に入れ替える

配信中は ISO をマウントしたままにします。上記の手動マウントは再起動後に解除されるため、配信再開前に再マウントしてください。

1. 新しい ISO を別名で搬入し、旧 ISO は復旧用に残します。
2. 各サーバーのパッケージ操作と自動更新が停止していることを確認し、配信側で `umount /var/www/html/rhel9` を実行します。失敗したら入れ替えを中止します。
3. 新しい ISO を同じ場所にマウントします。内部のディレクトリ構成が同じなら、各サーバーの `.repo` は変更不要です。
4. 利用側で XML の取得と `--refresh makecache` を再確認してから更新を再開します。失敗した場合は旧 ISO に戻して再確認します。ISO を戻しても、適用済みのパッケージは元に戻りません。
