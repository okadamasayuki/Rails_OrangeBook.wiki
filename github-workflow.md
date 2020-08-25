`(master)$ git pull origin master`

masterブランチを最新の状態にする。

`(master)$ git checkout -b Aug_25`

Aug_25というブランチを作成する。勝手に、Aug_25に切り替わる。

`(Aug_25) ファイルの変更する＝作業をする`

`(Aug_25)$ git add .`

`(Aug_25)$ git commit -m 'コメント'`

ここら辺は普段と同じ。

`(Aug_25)$ git push origin Aug_25`
ここで origin masterってしないように！

* pull request
  - base:master ... compare:Aug_25

* Merge pull request
  - これは Pull requests に存在する。

* Delete branch

`(Aug_25)$ git checkout master`

`(master)$ git pull origin master`

`(master)$ git branch -d Aug_25`

localのブランチを削除。

また、作業を始める時は、そのタイミングでブランチを作る（つまり、一番上に戻る）。