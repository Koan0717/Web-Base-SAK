# 2-3. Linuxコマンドの使用方法

- 書籍: LAMP講座 基礎 (`lamp-basics`)
- 単元ID: `2-3` / スライド枚数: 30枚

## 要約
Linuxの日常運用・開発に必須となる基本コマンドを体系的に学ぶ単元です。ファイル出力（cat/head/tail）、ディレクトリ操作（pwd/cd/ls/mkdir/mv/cp/rmdir/rm/touch）、権限管理（chmod/chown）、検索（find/grep）、プロセス確認（ps）、ユーザー・グループ管理（groupadd/useradd/passwd/userdel/su/exit）、およびアーカイブ・ダウンロード（tar/wget）の書式と主要オプションを網羅します。

## スライド一覧

### 1. オペレーティングシステム 目次（スライド 1）
2. 1. オペレーティングシステムとは / 2. 2. Linuxのディレクトリ構造 / 2. 3. コマンドの使用方法 / 2. 4. さまざまなファイル検索 / 2. 5. パッケージ管理用コマンド / 2. 6. Linux標準エディタ / 2. 7. ソースファイルによる環境構築

### 2. ファイル出力（スライド 2〜4）
- **cat**：ファイル内容を標準出力・連結（`-n` 全行に行番号、`-b` 非空行に行番号、`-s` 連続空白を1行に）
  ```bash
  cat sample1.txt
  cat -n sample2.txt
  cat sample1.txt sample2.txt > sample3.txt
  ```
- **head**：先頭部分を表示（デフォルト10行、`-c <バイト数>`、`-n <行数>`）
  ```bash
  head sample1.txt
  head -n 20 sample2.txt
  ```
- **tail**：末尾部分を表示（デフォルト10行、`-c <バイト数>`、`-n <行数>`、`-f` 追記監視）
  ```bash
  tail sample1.txt
  tail -n 20 sample2.txt
  ```

### 3. ディレクトリ・ファイル操作（スライド 5〜13）
- **pwd / cd**：カレントディレクトリの絶対パス表示・移動（`cd -` 直前、`..` 親、`.` カレント、`~` ホーム）
- **ls**：一覧表示（`-a` 隠しファイル含む、`-A` `.`と`..`除く、`-d` ディレクトリ自身、`-F` 種別記号、`-i` iノード、`-l` 詳細、`-t` 日付順）
  ```bash
  ls -alt file
  ls -al
  ```
- **mkdir**：空ディレクトリ作成（`-m` アクセス権指定、`-p` 親も同時作成）
  ```bash
  mkdir -p japan/aichi/nagoya
  ```
- **mv**：移動・名前変更（`-f` 強制上書き、`-i` 確認、`-u` 新しい場合中止）
  ```bash
  mv japan tokyo
  mv tokyo/aichi ./
  ```
- **cp**：コピー（`-f`、`-i`、`-p` 属性保持、`-R`/`-r` 再帰コピー、`-v` 詳細表示）
  ```bash
  cp sample3.txt sample4.txt
  cp -r tokyo hokkaido
  ```
- **rmdir / rm**：空ディレクトリ削除（`rmdir -p`）、ファイル・ディレクトリ削除（`rm -f/-i/-r`）
  ```bash
  rmdir -p japan/aichi/nagoya
  rm -r japan/aichi
  ```
- **touch**：空ファイル作成・タイムスタンプ変更（`-t [[CC]YY]MMDDhhmm.ss`、`-a` アクセス時刻、`-m` 修正時刻）
  ```bash
  touch anything
  ```

### 4. アクセス権・検索・プロセス（スライド 14〜20）
- **chmod**：アクセス権変更（`-R` 再帰、対象 `u/g/o/a`、操作 `+/-/=`、許可 `r/w/x` または数字表記）
  ```bash
  chmod ug+w anything
  chmod a+x anything
  chmod 444 anything
  ```
- **find**：ディレクトリ以下を再帰検索（`-name`、`-atime`、`-mtime`、`-perm`、`-size`、`-type f/d/l`、`-user`、`-uid`、`-print`）
  ```bash
  find . -name '*.log' -print
  find /var/log/cups/ -type f -print
  ```
- **grep**：正規表現で行検索（`-c` 行数、`-f` ファイルから読取、`-i` 大小無視、`-n` 行番号、`-v` 不一致、`-h` ファイル名非表示、`-E` 拡張正規表現）
  ```bash
  grep -i 'usb' /var/log/messages*
  grep -ci 'usb' /var/log/messages*
  ```
- **ps**：プロセス稼働状況表示（`a/f/u/x/w/-e/-l/-p<PID>`）
  ```bash
  ps aux
  ps aux | grep httpd
  ```

### 5. ユーザー・グループ・所有者管理（スライド 21〜27）
- **groupadd / groupdel**：グループ作成（`-g <GID>`）・削除（プライマリグループ利用中は削除不可）
- **useradd**：ユーザー作成（`-c`、`-d`、`-g` プライマリ、`-G` サブ、`-s` シェル、`-e MM/DD/YY` 有効期限）
  ```bash
  groupadd cgroup
  useradd -e 01/12/13 -G cgroup jerry
  ```
- **passwd**：パスワード変更・ロック（`-l` ロック、`-u` 解除）
- **userdel**：ユーザー削除（`-r` ホームディレクトリも同時削除）
  ```bash
  userdel -r jerry
  ```
- **chown**：所有者変更（rootのみ、`-R` 再帰、`.`または`:`で所有グループも同時指定）
  ```bash
  chown apache sample3.txt
  ```
- **su / exit**：ユーザー切替（`su -` で環境初期化、省略時root）・ログアウト（`exit`）

### 6. アーカイブ・ダウンロード（スライド 28〜30）
- **tar**：アーカイブ作成・展開・一覧（`c/t/x/r/--delete`、`f/v/z/j`）
  ```bash
  tar cvf etc.tar /etc
  tar xvf etc.tar
  tar cvfz etc.tar.gz /etc
  tar tf etc.tar.gz
  ```
- **wget**：Web/FTPからファイルダウンロード
  ```bash
  wget ftp://ftp.jaist.ac.jp/pub/apache/httpd/httpd-2.2.17.tar.gz
  ```
