# 便利スクリプト

## ローカルリポジトリを更新して、存在する全てのブランチを一覧表示する
```Shell
git fetch --prune origin && git checkout hackev/cpp/develop && git pull && clear && git branch -a
```

## 実行結果
```Shell
* hackev/cpp/develop
  remotes/origin/HEAD -> origin/hackev/cpp/develop
  remotes/origin/ev3way/cs/develop
  remotes/origin/ev3way/cs/feature/109
  remotes/origin/ev3way/cs/feature/109_2
  remotes/origin/ev3way/cs/feature/169
  remotes/origin/ev3way/cs/feature/180
  remotes/origin/ev3way/cs/feature/190
  remotes/origin/ev3way/cs/feature/312
  remotes/origin/hackev/cpp/develop
  remotes/origin/issues/691
  remotes/origin/issues/707
  remotes/origin/issues/710
  remotes/origin/issues/712
  remotes/origin/issues/732
  remotes/origin/issues/763
  remotes/origin/issues/765
```

## makeしたら、ファイルと結果のディレクトリの一覧を表示する
```Shell
clear ; ./scripts/createEnv_and_makeAll.sh && clear && date && echo  && echo hrp2/sdk/bin/app/hackEV/ && ll -h hrp2/sdk/bin/app/hackEV/ && echo  && echo hrp2/sdk/bin/img/hackEV/ && ll -h hrp2/sdk/bin/img/hackEV/
```

## 実行結果
```Shell
2016年  8月 13日 土曜日 20:08:46 JST

hrp2/sdk/bin/app/hackEV/
total 296K
drwxrwxr-x 3 masanori masanori 4.0K  8月 13 20:08 ./
drwxrwxr-x 3 masanori masanori 4.0K  8月 13 20:08 ../
-rwxrwxr-x 1 masanori masanori 266K  8月 13 20:08 hackEV.app*
-rw-rw-r-- 1 masanori masanori  14K  8月 13 20:08 hackEV.app.log
drwxrwxr-x 2 masanori masanori 4.0K  8月 13 20:08 OBJ/

hrp2/sdk/bin/img/hackEV/
total 3.4M
drwxrwxr-x 3 masanori masanori 4.0K  8月 13 20:08 ./
drwxrwxr-x 3 masanori masanori 4.0K  8月 13 20:08 ../
-rw-rw-r-- 1 masanori masanori  19K  8月 13 20:08 hackEV.img.log
-rwxrwxr-x 1 masanori masanori 2.7M  8月 13 20:08 hrp2*
drwxrwxr-x 3 masanori masanori 4.0K  8月 13 20:08 OBJ/
-rwxrwxr-x 1 masanori masanori 718K  8月 13 20:08 uImage*
```
