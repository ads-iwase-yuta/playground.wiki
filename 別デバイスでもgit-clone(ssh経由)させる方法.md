届いたPCでGithubとやり取りするときは元のPCの鍵をもって来る必要があります。
0. https://gitforwindows.org/
1. 元PCの `%USERPROFILE%.ssh` (= `C:\Users\ユーザー名\.ssh`) 下にある `id_rsa` と `id_rsa.pub` を新しいPCに運ぶ  
  ※転送する方法としては、slackの自分自身へのダイレクトメッセージでファイルを添付すると便利です。
2. 新しいPCの `%USERPROFILE%.ssh` へ受け取った `id_rsa` と `id_rsa.pub` を配置
3. コマンドプロンプトで
   ```
   cd リポジトリを置きたいディレクトリ
   git clone git@github.com:aistairc/qai-testbed.git
   ``` 