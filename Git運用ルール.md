## master 
- プロダクトとしてリリースするためのブランチ。リリースしたらタグ付けする。
## develop
- 開発ブランチ。コードが安定し、リリース準備ができたら master へマージする。リリース前はこのブランチが最新バージョンとなる。
## feature 
- 機能の追加。 develop から分岐し、 develop にマージする。
## ブランチ命名規則
- 書き命名規則に従い作業を行う
```
feature/作業者の名前/issues_ナンバー
```
- 例
```
feature/torishima/issues_123
```
### Git frow　参考
### 以下資料
- https://qiita.com/KosukeSone/items/514dd24828b485c69a05

## 特定のブランチをクローンする

注意！：僕が試した方法ですが、やり方は他にもあるので、ご参考程度に。

1, "git branch -r"　でリモートにあるリポジトリを確認
- (origin/HEAD -> master
 origin/development
 origin/master)

2, "git checkout -b ローカルでのブランチ名 リモートブランチ"
- （例：developブランチをdevelop（ローカルでのブランチ名）でクローンするなら、
　　git checkout -b develop origin/development"）

- 参照：https://qiita.com/shim0mura/items/85aa7fc762112189bd73

## リモートのfeatureブランチを削除した後、ローカルのfeatureブランチの対応について
- Q, featureブランチをdevelopブランチにマージした後、削除しました。しかし、ローカルのfeatureブランチはどうすれば？
- A, 手動で削除してください。