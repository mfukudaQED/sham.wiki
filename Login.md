## About
shamへの接続は公開鍵によるssh接続を用います。  
The connection to sham is made through an ssh connection using a public key.

## 公開鍵の作成方法(How to create a public key)
自分のPC上で、以下のコマンドでキーを作成します。[Ref](https://qiita.com/kazokmr/items/754169cfa996b24fcbf5)  
On your own PC, create a key with the following command
```
ssh-keygen -t rsa -b 4096 {-f <key_name>}
```
パスワードは必ず設定すること。  
Passwords must be set.

-f は鍵の名称を変えたい場合にパスから指定する。  
-f is specified from the path if you want to change the name of the key.

`-f /home/[user_name]/.ssh/[key_name]`  
指定しない場合は、 /home/[user名]/.ssh ディレクトリに以下の名前で、秘密鍵と公開鍵が作られる。  
If not specified, a private and public key will be created in the /home/[user name]/.ssh directory with the following name.  

秘密鍵(private key)：id_rsa  
公開鍵(public key)：id_rsa.pub

## 公開鍵登録の方法(How to register a public key)
管理者に公開鍵id_rsa.pubを送る。
Send the public key id_rsa.pub to the administrator.

## ssh接続(ssh connection)
host name：`sham.issp.u-tokyo.ac.jp`  
例えば、アカウント名「t0001」でshamに接続する場合、  
For example, if you connect to sham with the account name "t0001",
```
ssh -YC t0001@sham.issp.u-tokyo.ac.jp
```
※現在、ISSPへVPN接続していない限り接続できません。  
（Currently, you cannot connect unless you have a VPN connection to ISSP.）

## ~/.ssh/configの設定
毎回上記のssh接続を書くのは大変なので、
configファイルに接続方法などを記載しておくと便利。  
以下の内容を ~/.ssh/configに記述しておく。  
Since it is difficult to write the above ssh connection each time,  
it is convenient to describe the connection method, etc. in the config file.  
The following should be written in ~/.ssh/config.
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
Change the user name and private key PATH as appropriate.  
sshの際に上記のconfigファイルが自動で読み込まれる。  
The above config file is automatically loaded during ssh.  
shamへの接続は、以下を実行すれば良い。  
To connect to sham, simply do the following
```
ssh sham
```




