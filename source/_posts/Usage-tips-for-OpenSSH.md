---
title: 记录OpenSSH的一些技巧
date: 2024-12-30 02:57:59
tags: 
  - OpenSSH
categories:
  - 笔记
---
## 在使用GitHub SSH Publickey时
在我使用Github SSH Publickey时经常需要输入一条命令
```bash
ssh -T git@github.com
```
这条命令的目的是为了检验你的SSH Publickey有没有正确上传至Github的服务器，是一条非常实用的命令。如果成功则显示
```bash
ssh -T git@github.com
> Hi <your_username>! You've successfully authenticated...
```
## 对于拥有多密钥文件的我来说
我是OpenSSH的日常使用者，所以我有很多密钥文件。例如：`Github`，`MyUbuntu`等等，这也是方便我区分他们具体是为谁提供的。这本身没有什么问题，但是`-T`参数默认并不读取我自定义的密钥文件，如下所示：
```bash
ssh -T git@github.com
> Permission denied (publickey).
```
根据错误提示，我找到了[Github Docs当中的这个文章](https://docs.github.com/zh/authentication/troubleshooting-ssh/error-permission-denied-publickey?platform=linux)提到的`ssh -vT`参数，于是我得到这样的输出：
![ssh -vT的输出](https://maxpcimg.cc/i/2024/12/30/6771a9f846b03.png)
可以看出，这个命令只能读取默认的命名格式，对此ChatGPT给出一个解决方案：
```bash
ssh -i ~/.ssh/custom_key -T git@github.com
```
经过测试是可行的。
## 对于后续使用
ChatGPT同时也指出，为了之后方便使用，你还可以通过编辑 `~/.ssh/config` 文件来简化连接配置，避免每次都要手动指定密钥文件。
```bash
Host github.com
  HostName github.com
  User git
  IdentityFile ~/.ssh/custom_key
```
