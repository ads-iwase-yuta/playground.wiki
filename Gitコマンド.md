## rebase(interactiveモード) 

`git rebase -i head~さかのぼる個数`
- [commitの順序交換](http://labs.timedia.co.jp/2010/11/git-reorder-commits.html)
- [commitの合成](https://qiita.com/KTakata/items/d33185fc0457c08654a5#git-rebase--i---interactive)
- [commitメッセージの修正](https://qiita.com/oh_seibo/items/6a274423f8987456aee2)

### 参考
- [こわくない Git | Slideshare](https://www.slideshare.net/kotas/git-15276118)
  - rebaseの理論解説

---

# ここから3/26で追加分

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

## 追跡対象外のファイルを消す
```sh
git clean -Xdf
```
* Xオプション: gitignoreによって追跡対象外となったファイルを探索する
* dオプション: ディレクトリも探索する
* fオプション: このコマンドに公開しない場合は `f`, 事前に削除対象リストを見たい場合は `n`

### 参考
- [git - Gitでブランチを付け替えるにはどうしたらよいでしょうか？ - スタック・オーバーフロー](https://ja.stackoverflow.com/questions/3168/git%E3%81%A7%E3%83%96%E3%83%A9%E3%83%B3%E3%83%81%E3%82%92%E4%BB%98%E3%81%91%E6%9B%BF%E3%81%88%E3%82%8B%E3%81%AB%E3%81%AF%E3%81%A9%E3%81%86%E3%81%97%E3%81%9F%E3%82%89%E3%82%88%E3%81%84%E3%81%A7%E3%81%97%E3%82%87%E3%81%86%E3%81%8B])

## リモートで削除したはずなのに手元では残っているブランチ(幽霊ブランチ)を削除する

```sh
git fetch --prune
```