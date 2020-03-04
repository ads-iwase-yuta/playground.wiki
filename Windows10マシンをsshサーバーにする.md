
## sshサーバーを有効化
1. 設定→アプリ→アプリと機能→オプション機能の管理
2. 機能の追加→OpenSSHサーバー→インストール
3. sshサーバー起動<br>管理者権限上のpowershellで以下を実行
    ```sh
    Start-Service sshd
    ```

参考: https://www.atmarkit.co.jp/ait/articles/1903/28/news005.html

## 鍵認証を有効化
1. `C:\ProgramData\ssh\sshd_config` の最後の2行の行頭に `#` をつけてコメントアウトする。
    ```
    # Match Group administrators
    #        AuthorizedKeysFile __PROGRAMDATA__/ssh/administrators_authorized_keys
    ```
2. 公開鍵(一般的に拡張子 `.pub` の方の鍵)を `%USERPROFILE%\.ssh\authorized_keys` として配置(ファイル名は `authorized_keys` に変更する)
3. sshサービスを再起動<br>管理者権限上のpowershellで以下を実行
    ```sh
    Restart-Service sshd
    ```

## パスワード認証を無効化
1. `C:\ProgramData\ssh\sshd_config` に `PasswordAuthentication no` と設定する
   ```
   #PasswordAuthentication yes
   ```
   ↓
   ```
   PasswordAuthentication no
   ```
2. sshサービスを再起動<br>管理者権限上のpowershellで以下を実行
    ```sh
    Restart-Service sshd
    ```

参考: https://www.server-world.info/query?os=Other&p=windows10&f=4

## 鍵を用いてssh
- 秘密鍵(一般的に拡張子無しの方の鍵)を用いてsshする
    ```sh
    ssh ユーザー名@アドレス -i 鍵の場所
    ```