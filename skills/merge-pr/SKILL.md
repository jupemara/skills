---
name: merge-pr
description: 今いる git repository の PR を main の先端に rebase してからマージし, マージが終わるまで待つ. 引数は PR の番号. 利用者がその PR をマージしてよいと言ったときだけ使う
argument-hint: <番号>
---
次の 2 つの command を順にそのまま実行し, 結果を伝える. 失敗したら, ほかの方法でマージせずに止まる.

1. main の先端に rebase し, 必須の検査が通ったら GitHub がマージするよう予約する

```sh
gh pr update-branch $0 --rebase && gh pr merge $0 --merge --auto
```

2. マージされるまで待つ. マージされたら成功で終わる. 必須の検査が落ちたとき, PR がマージされずに閉じられたとき, main が進んで PR が古くなったとき (BEHIND), 衝突したとき (DIRTY), PR を読めなかったときは失敗で終わる. 失敗で終わっても, 自動マージの予約は残る. 読むだけの command なので, timeout を 600000 にして実行し, 時間切れで止まったら同じ command をもう一度実行する. 3 回時間切れになったら止まり, そのときの PR の状態を伝える

```sh
while sleep 15; do
  s=$(gh pr view $0 --json state,mergeStateStatus -q '.state + " " + .mergeStateStatus') || exit 1
  case $s in MERGED*) exit 0;; CLOSED*|*BEHIND|*DIRTY) echo "$s"; exit 1;; esac
  gh pr checks $0 --required --json bucket,name -q '.[] | .bucket + " " + .name' | grep '^fail' && exit 1
done
```
