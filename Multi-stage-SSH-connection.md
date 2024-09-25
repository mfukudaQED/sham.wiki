For Multi stage SSH connection (local PC → clusterA → clusterB),   
write `./ssh/config` as follows.
```
Host clusterA
  HostName clusterA.issp.u-tokyo.ac.jp
  User username
  IdentityFile ~/.ssh/clusterA/id_rsa
  StrictHostKeyChecking no
  ForwardX11 yes
  ForwardAgent yes

Host clusterB
  HostName sham.issp.u-tokyo.ac.jp
  User username
  ProxyCommand ssh -q clusterA -W %h:%p
  IdentityFile ~/.ssh/clusterB/id_rsa
```

Then, you can connect to the clusterB as
```
ssh clusterB
```