本文書には、Windows PCで秘密鍵と公開鍵を作成し、GitHub.comと関連付ける方法を記載する。  
本手順を実行すると、push、または、pullの時にパスワード入力を求められなくなる。

# 準備
[開発環境を構築する](../wiki/開発環境構築_開発環境)

# 資料
* [SSH認証キーをBitbucket/GitHubに設定しよう！ [Mac簡単手順] - 酒と泪とRubyとRailsと](http://morizyun.github.io/blog/ssh-key-bitbucket-github/)
* [SSH接続設定 | 逆引きGit | サルでもわかるGit入門 ～バージョン管理を使いこなそう～ | どこでもプロジェクト管理バックログ](http://www.backlog.jp/git-guide/reference/ssh.html)
* [SSHの公開鍵を作成しGithubに登録する手順 - mon_sat at Co-Edo（半年前の自分への教科書 / 別院）](http://monsat.hatenablog.com/entry/generating-ssh-keys-for-github)
+ [GitHub: SSH鍵認証しているはずなのにパスワードを求められるを解決する方法 | deadwood](http://www.d-wood.com/blog/2013/08/29_4522.html)

# 手順
## 1. ssh keyを作成する
Git Bash、または、SourceTreeでターミナルを起動し、以下のコマンドを入力する
```
mkdir ~/.ssh
cd ~/.ssh
ssh-keygen -t rsa -C {youraccount_for_GitHub@*******.***}
chmod 600 id_rsa
```

途中で、以下の入力が求められるが、何も指定せずにEnterで良い
```
Enter file in which to save the key (/{User}/.ssh/id_rsa):
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
```

## 2. ssh keyをクリップボードにコピーする
* 2-1. ```cat is_rsa.pub``` を実行する
* 2-2. 2-1の出力結果をクリップボードにコピーする
* 2-3. メモ帳を起動し、貼り付ける
* 2-4. 改行コードを取り除き、全文をコピーする

## 3. GitHub.comでssh keyの登録をおこなう
[SSH keys](https://github.com/settings/ssh)を開き、2でコピーしたssh keyを登録する

## 4. git remote set-url
* 4-1. GitHub.comのプロジェクトのページを開き、SSHの情報をcloneする
* 4-2. Git Bash、または、SourceTreeでターミナルを起動する
* 4-3. プロジェクトのルートで ```git remote set-url origin {Copied in Step. 4-1}''' を入力する

# 実行結果
git pullを実行しても、パスワードを聞かれない
```
$ git pull
Warning: Permanently added the RSA host key for IP address '***.***.***.***' to the list of known hosts.
Already up-to-date.
```