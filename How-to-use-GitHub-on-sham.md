To use github on a remote PC cluster, you need to use ssh-agent.  
It is easier to use "keychain" to simplify the use of ssh-agent, although you use ssh-agent itself on the local PC.
[Ref](https://qiita.com/tukiyo3/items/045f86c4242ec53953e2)
You don't need any setting on remote PC clusters.

## Case1: use keychain
```
apt install keychain
keychain ~/.ssh/id_rsa ~/.ssh/id_rsa2
```

### For fish shell
Write in your `~/.config/fish/config.fish`.
```
set -lx SHELL fish
eval (keychain --eval --agents ssh -Q --quiet ~/.ssh/id_rsa ~/.ssh/id_rsa2 --nogui)
```

### For bash
Write in your `~/.bashrc`
```
keychain ~/.ssh/id_rsa ~/.ssh/work/id_rsa
source $HOME/.keychain/$HOSTNAME-sh
```

## Case2: Without using keychain
```
ssh-agent bash
ssh-add
ssh-add ~/.ssh/work_id_rsa
```

## For both Cases
Example of `~/.ssh/config`
```
 Host example.com
   ForwardAgent yes
```
