## groupの作成

- groupの確認
```
$ cat /etc/group
```

- "guest"というgroupを作成
```
$ groupadd guest
```

- グループの設定
```
usermod -aG ozaki_lab,guest ${NEWUSER}
```

- "guest"というgroupに所属する人の確認
```
$ getent group guest
```

