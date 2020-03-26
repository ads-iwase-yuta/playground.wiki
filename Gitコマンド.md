## rebase(interactiveモード) 

`git rebase -i head~さかのぼる個数`
- [commitの順序交換](http://labs.timedia.co.jp/2010/11/git-reorder-commits.html)
- [commitの合成](https://qiita.com/KTakata/items/d33185fc0457c08654a5#git-rebase--i---interactive)
- [commitメッセージの修正](https://qiita.com/oh_seibo/items/6a274423f8987456aee2)

### 参考
- [こわくない Git | Slideshare](https://www.slideshare.net/kotas/git-15276118)
  - rebaseの理論解説

---

## 直前のコミットボタンを取り消す(つまり、変更内容は残ったまま未ステージ状態に戻る)

```sh
git reset --soft HEAD~1
```

## 直前のコミット内容を完全に消去する(変更内容は消え去る)

```sh
git reset --hard HEAD~1
```

## 別ブランチのコミット1つを自身のブランチに引っ張ってくる

```sh
git cherry-pick コミットID
```

## ブランチの始点を最新のmasterに変更する

1. 最新のmasterに更新
    ```sh
    git checkout master
    git pull
    ```
2. 自分のブランチに戻る
    ```
    git checkout ブランチ名
    ```
3. ブランチの始点を最新のmasterに
    ```
    git rebase master
    ```