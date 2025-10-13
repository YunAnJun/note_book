#git学习记录

## ssh key是什么
就是一对密钥，公匙放在服务器上，而私匙放在本地。

## ssh key的生成
git命令本身就包含ssh-keygen的生成命令，所以在任意安装了git的电脑上都可以直接运行以下案例：

```

D:\行政>ssh-keygen -t ed25519 -C "3038146754@qq.com"
Generating public/private ed25519 key pair.
Enter file in which to save the key (C:\Users\yun_an/.ssh/id_ed25519):
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
Your identification has been saved in C:\Users\yun_an/.ssh/id_ed25519
Your public key has been saved in C:\Users\yun_an/.ssh/id_ed25519.pub
The key fingerprint is:
SHA256:DR0uQRcjGkvePc1j39tcY0Wu2VKcHd/N7vXchnCW5QM 3038146754@qq.com
The key's randomart image is:
+--[ED25519 256]--+
|      o.+ =.   ..|
|     o = B =   =B|
|      + + = =E .%|
|         + o o.@.|
|        S . . O+B|
|             +.*X|
|              ..O|
|               . |
|                 |
+----[SHA256]-----+

```

```
Enter file in which to save the key (/home/you/.ssh/id_ed25519):
```
直接回车表示保存到默认位置（推荐）。

或者你也可以自定义路径，例如：~/.ssh/id_gitea

```
Enter passphrase (empty for no passphrase):
```
输入密码表示为私钥加一层保护；
直接回车表示不设置密码。

__生成后会有两个文件：__
~/.ssh/id_ed25519        # 私钥（保密）
~/.ssh/id_ed25519.pub    # 公钥（上传到 Gitea）

## ssh key的使用
现在只需要使用私钥访问服务器即可。