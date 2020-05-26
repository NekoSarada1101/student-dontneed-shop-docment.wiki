# 用語
この辺を見ておけばいいと思います。  

[【イラストで覚える】初心者のためのGitとGitHub用語集](https://zukulog098r.com/git/)  
[【Git】オレならこう説明する！Git初心者への用語説明](https://qiita.com/nnahito/items/e546b27f73e7be131d4e)

# 大まかな流れ
1. 変更したファイルの中からcommitしたいファイルをインデックスにadd  
2. commitメッセージを記述してローカルリポジトリにcommit  
3. commitをGitHubのリモートリポジトリにpush

# 使い方
## 1. 変更したファイルの中からcommitしたいファイルをインデックスにadd

![git add](https://github.com/Sarada1101/student_dontneed_shop/wiki/images/git_add.png)

* commit一覧の一番上の行（//WIPと表示されているところ）をクリックすると右側のUnstaged Filesに変更したファイルの一覧が表示される

* インデックスにaddしたいファイルにカーソルを当ててStage Fileをクリック  
全てのファイルを一括でaddしたいなら上にあるStage all changesをクリック

* unstaged Filesに表示されるのはstudent_dontneed_shopフォルダ以下の場所で行った変更のみ。他のフォルダで行った作業は表示されないので注意
<br>

## 2. commitメッセージを記述してローカルリポジトリにcommit

![git commit](https://github.com/Sarada1101/student_dontneed_shop/wiki/images/git_commit.png)

* Staged Filesにaddしたファイルの一覧が表示される

* commitしたいファイルを全てaddしたらcommitメッセージを記述する

* commitメッセージを記述したら下のCommit changesをクリック  
commitを一つ前のcommitに含めたい時はAmendのチェックボックスをチェックしてからcommitする
<br>

## 3. commitをGitHubのリモートリポジトリにpush

![git push](https://github.com/Sarada1101/student_dontneed_shop/wiki/images/git_push.png)

* リモートリポジトリにpushしたいファイルを全てcommitしたらpushをクリック
<br>

![github commit](https://github.com/Sarada1101/student_dontneed_shop/wiki/images/github_commit.png)
<br>

![github commit view](https://github.com/Sarada1101/student_dontneed_shop/wiki/images/github_commit_view.png)
