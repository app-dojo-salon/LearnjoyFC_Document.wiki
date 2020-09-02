##### Git frow　参考

## master 
- プロダクトとしてリリースするためのブランチ。リリースしたらタグ付けする。
## develop
- 開発ブランチ。コードが安定し、リリース準備ができたら master へマージする。リリース前はこのブランチが最新バージョンとなる。
## feature 
- 機能の追加。 develop から分岐し、 develop にマージする。

##### 上記運用ルールで開発していく
以下資料
- https://qiita.com/KosukeSone/items/514dd24828b485c69a05
##### ブランチ命名規則
書き命名規則に従い作業を行う
- feature/作業者の名前/lssuesナンバー