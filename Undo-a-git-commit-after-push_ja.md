# 誤ってpushしたりConflictした際の、回復方法メモ  
## 1. sshプロトコルにて対象のリポジトリに接続する。  
## 2. pushを取り消したいブランチに移動する。  

```
git checkout [branch-name]
```
## 3. pushされた記録を確認し、戻したいポイントの値を確認する。

```
git log --oneline
```
## 4. 戻したいポイントの値を指定してリセットをかける。

```
git reset --hard XXXXXXX
```
## 5. 強制pushを実施する。

```
git push -f
```