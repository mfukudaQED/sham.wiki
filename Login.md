## About
shamへの接続は公開鍵によるssh接続を用います。

## 公開鍵の作成方法
自分のPC上で、以下のコマンドでキーを作成します。[Ref](https://qiita.com/kazokmr/items/754169cfa996b24fcbf5)
```
ssh-keygen -t rsa -b 4096 {-f <key_name>}
```
パスワードは必ず設定すること。

-f は鍵の名称を変えたい場合にパスから指定する。  
`-f /home/[user_name]/.ssh/[key_name]`  
指定しない場合は、 /home/[user名]/.ssh ディレクトリに以下の名前で、秘密鍵と公開鍵が作られる。  
秘密鍵：id_rsa  
公開鍵：id_rsa.pub

## 公開鍵登録の方法
管理者に公開鍵id_rsa.pubを送る。

## ssh接続
ホスト名：`sham.issp.u-tokyo.ac.jp`  
例えば、アカウント名「t0001」でshamに接続する場合、
```
ssh -YC t0001@sham.issp.u-tokyo.ac.jp
```
※現在、ISSPへVPN接続していない限り接続できません。
（Currently, you cannot connect unless you have a VPN connection to ISSP.）

## ~/.ssh/configの設定
毎回上記のssh接続を書くのは大変なので、
configファイルに接続方法などを記載しておくと便利。  
以下の内容を ~/.ssh/configに記述しておく。
```
### Setting for all Hosts ###
Host *
  # Keep connecting ssh
  ServerAliveInterval 15
  ServerAliveCountMax 10

### Setting for individual Hosts ###
Host sham
  HostName sham.issp.u-tokyo.ac.jp
  User t0001
  IdentityFile ~/.ssh/sham/id_rsa
  ForwardX11 yes
  ForwardAgent yes
```
ユーザ名や秘密鍵のpathを適宜変更する。  
sshの際に上記のconfigファイルが自動で読み込まれる。  
shamへの接続は、
```
ssh sham
```
とすればよい。



