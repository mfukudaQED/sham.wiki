## About
shamへの接続は公開鍵によるssh接続を用います。

## 公開鍵の作成方法
以下のコマンドでキーを作成します。[Ref](https://qiita.com/kazokmr/items/754169cfa996b24fcbf5)
```
ssh-keygen -t rsa -b 4096 {-f <key_name>}
```

-f は鍵の名称を変えたい場合にパスから指定する。  
`-f /home/[user_name]/.ssh/[key_name]`  
指定しない場合は、 /home/[user名]/.ssh ディレクトリに以下の名前で、秘密鍵と公開鍵が作られる。  
秘密鍵：id_rsa  
公開鍵：id_rsa.pub

## 