---
layout: post
title: Windows 11 装机：跳过联网与 KMS 激活
author: eko.zhan
categories: Summary
tags: windows
banner:
  image: ./assets/images/banners/banner-1.jpg
  opacity: 0.8
---

# Windows 11 装机：跳过联网与 KMS 激活

全新的 Windows 11 在 OOBE（开箱体验）阶段会强制联网并要求登录 Microsoft 账户，无法直接创建本地账户。下面记录两个常用操作：跳过联网建立本地账户，以及安装完成后的 KMS 激活。

## 跳过联网，创建本地账户

在 OOBE 的联网页面按快捷键打开命令提示符：

- 普通键盘：`Shift + F10`
- 笔记本（F 键默认是功能键）：`Shift + Fn + F10`

在弹出的 cmd 窗口中输入：

```shell
start ms-cxh:localonly
```

随后会弹出本地账户设置窗口，填写用户名和密码即可。设置完成后 OOBE 会直接进入本地账户，整个流程无需联网。

> 该命令仅用于创建本地账户，不会影响后续正常登录 Microsoft 账户。

## KMS 激活

系统装好后，以**管理员身份**打开命令提示符，依次执行：

```shell
slmgr -ipk W269N-WFGWX-YVC9B-4J6C9-T83GX
slmgr -skms kms.0t.net.cn
slmgr -ato
```

| 命令 | 说明 |
|:--|:--|
| `slmgr -ipk <密钥>` | 安装产品密钥。`W269N-WFGWX-YVC9B-4J6C9-T83GX` 是 Windows 10/11 专业版的 KMS 客户端密钥（GVLK） |
| `slmgr -skms <地址>` | 指定 KMS 服务器地址 |
| `slmgr -ato` | 向 KMS 服务器发起激活 |

验证激活状态：

```shell
slmgr -xpr
```

> KMS 激活的有效期为 180 天，到期后需要重新连接 KMS 服务器续期；请仅在拥有合法授权的环境中使用。

## 小结

1. `Shift + F10`（或 `Shift + Fn + F10`）打开 cmd；
2. `start ms-cxh:localonly` 跳过联网，建立本地账户；
3. `slmgr -ipk`、`slmgr -skms`、`slmgr -ato` 三步完成 KMS 激活。
