suse 登陆失败

```
2018-01-30T09:17:13.802443+08:00 linux-hdci sshd[12701]: pam_unix(sshd:auth): authentication failure; logname= uid=0 euid=0 tty=ssh ruser= rhost=【访问机器的IP】  user=root
2018-01-30T09:17:16.132985+08:00 linux-hdci sshd[12699]: error: PAM: Authentication failure for root from 【访问机器的IP】
```
suse 使用密码登陆成功
```
2018-01-30T10:32:53.428464+08:00 host-172-17-17-119 sshd[9433]: Accepted keyboard-interactive/pam for root from 172.17.17.4 port 58584 ssh2
2018-01-30T10:32:53.430298+08:00 host-172-17-17-119 sshd[9433]: pam_unix(sshd:session): session opened for user root by (uid=0)
2018-01-30T10:32:53.432083+08:00 host-172-17-17-119 kernel: [68539.050162] type=1006 audit(1517279573.424:219): pid=9433 uid=0 old auid=4294967295 new auid=0 old ses=4294967295 new ses=181 res=1
```
使用私钥登陆成功
```
2018-01-30T09:21:09.615086+08:00 linux-hdci sshd[12727]: Accepted publickey for root from 【访问机器的IP】 port 60543 ssh2: RSA xxxxxxxx [MD5]
2018-01-30T09:21:09.617901+08:00 linux-hdci sshd[12727]: pam_unix(sshd:session): session opened for user root by (uid=0)
2018-01-30T09:21:09.620519+08:00 linux-hdci kernel: [53959.936818] type=1006 audit(1517275269.612:165): pid=12727 uid=0 old auid=4294967295 new auid=0 old ses=4294967295 new ses=127 res=1
```