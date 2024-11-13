## NTPの設定方法
### ログインノード側
`/etc/chrony.conf`の以下の部分を編集する。

```
# Please consider joining the pool (http://www.pool.ntp.org/join.html).
pool 2.rhel.pool.ntp.org iburst


# Allow NTP client access from local network.
allow 192.168.0.0/24
```

編集後、管理ノードのサービスを再起動する。
```
$ systemctl restart chronyd.service
```

### 計算ノード側
sshで計算ノードにログインする。
```
$ ssh sham-01
```

`/etc/chrony.conf`の以下の部分を編集する。
```
# Please consider joining the pool (http://www.pool.ntp.org/join.html).
pool　192.168.0.100/24 iburst
```
ここで、`192.168.0.100`は管理ノードのサブネットである。  
編集後、計算ノードのサービスを再起動する。
```
$ systemctl restart chronyd.service
```
以下のコマンドで実際に管理ノードと時刻の同期ができているかを確認。
```
$ chronyc sources
```
