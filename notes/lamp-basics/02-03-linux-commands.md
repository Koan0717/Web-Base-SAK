# 📘 LAMP講座 基礎 / 2-3. Linuxコマンドの使用方法 勉強ノート

> [📄 完全テキスト](../../text/lamp-basics/02-03-linux-commands.md) ｜ [📝 確認問題](../../quiz/lamp-basics-quiz.md) ｜ [第1回まとめ](../by-lesson/lesson-01.md)

## ✅ 学習成果チェックリスト（シラバス）

- [ ] LAMP環境の構築
- [ ] Linuxの基本的なコマンド操作

## 📌 単元要約

Linuxの日常運用・開発に必須となる基本コマンドを体系的に学ぶ単元です。ファイル出力（cat/head/tail）、ディレクトリ操作（pwd/cd/ls/mkdir/mv/cp/rmdir/rm/touch）、権限管理（chmod/chown）、検索（find/grep）、プロセス確認（ps）、ユーザー・グループ管理（groupadd/useradd/passwd/userdel/su/exit）、およびアーカイブ・ダウンロード（tar/wget）の書式と主要オプションを網羅します。

## 📝 要点サマリー

- ファイル出力には cat（全体・連結）、head（先頭10行）、tail（末尾10行、-fで追記監視）を使う
- ディレクトリ・ファイル操作は pwd・cd・ls（-alで隠しファイル含む詳細）、mkdir -p、mv、cp -r、rmdir、rm -r、touch を使う
- chmod は記号表記（u/g/o/a、+/-/=、r/w/x）または数字表記（444など）でパーミッションを変更し、chown はroot権限で所有者を変更する
- find はディレクトリ配下を再帰的に条件検索（-name、-type f/d/l、-mtime など）、grep は正規表現でファイル内容を行検索（-i/-c/-n/-v/-E）する
- ps aux で実行中プロセスを確認でき、`ps aux | grep httpd` のようにパイプと組み合わせてデーモン稼働を確認する
- ユーザー・グループ管理には groupadd/groupdel、useradd/userdel -r、passwd（-l/-u）、su -（環境初期化して切替）、exit を使う
- tar は c（作成）・x（展開）・t（一覧）に f（ファイル名）・v（詳細）・z（gzip）・j（bzip2）を組み合わせて使い、wget はURLからファイルをダウンロードする

## 💻 重要コマンド・コード例

**ページ2（2. 3. Linuxコマンドの使用方法）**

```
cat sample1.txt
```

**ページ2（2. 3. Linuxコマンドの使用方法）**

```
cat -n sample2.txt
```

**ページ2（2. 3. Linuxコマンドの使用方法）**

```
cat sample1.txt sample2.txt > sample3.txt
```

**ページ3（2. 3. Linuxコマンドの使用方法）**

```
head sample1.txt
```

**ページ3（2. 3. Linuxコマンドの使用方法）**

```
head -n 20 sample2.txt
```

**ページ4（2. 3. Linuxコマンドの使用方法）**

```
tail sample1.txt
```

**ページ4（2. 3. Linuxコマンドの使用方法）**

```
tail -n 20 sample2.txt
```

**ページ5（2. 3. Linuxコマンドの使用方法）**

```
pwd
```

**ページ5（2. 3. Linuxコマンドの使用方法）**

```
cd [オプション] [移動先ディレクトリ]
```

**ページ6（2. 3. Linuxコマンドの使用方法）**

```
ls [オプション] [ファイル名/ディレクトリ名]
```

**ページ7（2. 3. Linuxコマンドの使用方法）**

```
ls -alt file
```

**ページ7（2. 3. Linuxコマンドの使用方法）**

```
ls -al
```

**ページ8（2. 3. Linuxコマンドの使用方法）**

```
mkdir -p japan/aichi/nagoya
```

**ページ9（2. 3. Linuxコマンドの使用方法）**

```
mv japan tokyo
```

**ページ9（2. 3. Linuxコマンドの使用方法）**

```
mv tokyo/aichi ./
```

**ページ10（2. 3. Linuxコマンドの使用方法）**

```
cp sample3.txt sample4.txt
```

**ページ10（2. 3. Linuxコマンドの使用方法）**

```
cp -r tokyo hokkaido
```

**ページ11（2. 3. Linuxコマンドの使用方法）**

```
rmdir -p japan/aichi/nagoya
```

**ページ12（2. 3. Linuxコマンドの使用方法）**

```
rm -r japan/aichi
```

**ページ13（2. 3. Linuxコマンドの使用方法）**

```
touch anything
```

**ページ14（2. 3. Linuxコマンドの使用方法）**

```
chmod [オプション] アクセス権 ファイル名
```

**ページ15（2. 3. Linuxコマンドの使用方法）**

```
chmod ug+w anything
```

**ページ15（2. 3. Linuxコマンドの使用方法）**

```
chmod a+x anything
```

**ページ15（2. 3. Linuxコマンドの使用方法）**

```
chmod 444 anything
```

**ページ16（2. 3. Linuxコマンドの使用方法）**

```
find [検索ディレクトリ] [検索式]
```

**ページ17（2. 3. Linuxコマンドの使用方法）**

```
find . -name '*.log' -print
```

**ページ17（2. 3. Linuxコマンドの使用方法）**

```
find /var/log/cups/ -type f -print
```

**ページ18（2. 3. Linuxコマンドの使用方法）**

```
grep [オプション] 検索パターン [ファイル名]
```

**ページ19（2. 3. Linuxコマンドの使用方法）**

```
grep -i 'usb' /var/log/messages*
```

**ページ19（2. 3. Linuxコマンドの使用方法）**

```
grep -ci 'usb' /var/log/messages*
```

**ページ20（2. 3. Linuxコマンドの使用方法）**

```
ps aux
```

**ページ20（2. 3. Linuxコマンドの使用方法）**

```
ps aux | grep httpd
```

**ページ21（2. 3. Linuxコマンドの使用方法）**

```
groupadd bgroup
```

**ページ21（2. 3. Linuxコマンドの使用方法）**

```
groupdel bgroup
```

**ページ22（2. 3. Linuxコマンドの使用方法）**

```
groupadd cgroup
```

**ページ22（2. 3. Linuxコマンドの使用方法）**

```
useradd -e 01/12/13 -G cgroup jerry
```

**ページ22（2. 3. Linuxコマンドの使用方法）**

```
chage -l jerry
```

**ページ23（2. 3. Linuxコマンドの使用方法）**

```
passwd
```

**ページ24（2. 3. Linuxコマンドの使用方法）**

```
userdel -r jerry
```

**ページ25（2. 3. Linuxコマンドの使用方法）**

```
chown apache sample3.txt
```

**ページ26（2. 3. Linuxコマンドの使用方法）**

```
su -
```

**ページ27（2. 3. Linuxコマンドの使用方法）**

```
su cyberam
```

**ページ27（2. 3. Linuxコマンドの使用方法）**

```
whoami
```

**ページ27（2. 3. Linuxコマンドの使用方法）**

```
exit
```

**ページ28（2. 3. Linuxコマンドの使用方法）**

```
tar [オプション] [ファイル名/ディレクトリ名]
```

**ページ29（2. 3. Linuxコマンドの使用方法）**

```
tar cvf etc.tar /etc
```

**ページ29（2. 3. Linuxコマンドの使用方法）**

```
tar xvf etc.tar
```

**ページ29（2. 3. Linuxコマンドの使用方法）**

```
tar cvfz etc.tar.gz /etc
```

**ページ29（2. 3. Linuxコマンドの使用方法）**

```
tar tf etc.tar.gz
```

**ページ30（2. 3. Linuxコマンドの使用方法）**

```
wget ftp://ftp.jaist.ac.jp/pub/apache/httpd/httpd-2.2.17.tar.gz
```

## 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| cat / head / tail | ファイル内容を表示するコマンド。catは全行出力・連結、headは先頭10行、tailは末尾10行（-fで追記監視）。 |
| pwd / cd / ls | カレントディレクトリの絶対パス表示（pwd）、移動（cd）、ファイル一覧表示（ls -alなど）。 |
| mkdir / rmdir / rm | ディレクトリ作成（mkdir -p）、空ディレクトリ削除（rmdir -p）、ファイル・ディレクトリ削除（rm -rf）。 |
| mv / cp / touch | 移動・名前変更（mv）、コピー（cp -r/-p）、空ファイル作成・タイムスタンプ更新（touch）。 |
| chmod / chown | アクセス権変更（chmod u/g/o/a +/-/= r/w/x または数字表記）と、所有者変更（chown、rootのみ実行可）。 |
| find | 指定ディレクトリ以下を再帰的に検索するコマンド（-name、-type、-mtime、-perm、-user 等）。 |
| grep | ファイルや標準入力から正規表現パターンに一致する行を検索するコマンド（-i/-c/-n/-v/-E）。 |
| ps | 現在実行中のプロセスを表示するコマンド（ps aux、ps -ef など）。 |
| useradd / userdel / passwd | ユーザー作成（useradd -G/-e等）、削除（userdel -rでホームも削除）、パスワード変更・ロック（passwd -l/-u）。 |
| groupadd / groupdel | 新規グループ作成（groupadd -g）と既存グループ削除（groupdel、プライマリグループ利用中は不可）。 |
| su / exit | 別ユーザーへの一時切替（su - で環境も初期化、省略時はroot）と、ログイン中シェルからのログアウト（exit）。 |
| tar | アーカイブの作成（c）・展開（x）・一覧（t）を行うコマンド。fでファイル指定、zでgzip、jでbzip2圧縮解凍。 |
| wget | Web/FTPのURLを指定してファイルをダウンロードするコマンド。途中再開や再帰ダウンロードにも対応。 |

## ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く
