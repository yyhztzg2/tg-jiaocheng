---
title: 如何使用 TDATA 文件登录 Telegram 账号
description: TDATA 是 Telegram Desktop 的本地数据, 直接替换实现免验证登录
---

# 如何使用 TDATA 文件登录 Telegram 账号

> 📌 **[完整版含每一步截图 → tgmaihao.com/jiaocheng/tdata-login](https://tgmaihao.com/jiaocheng/tdata-login)**

TDATA 是 Telegram Desktop 客户端的**本地数据文件夹**, 卖家把它给你, 你替换到自己电脑的 Telegram Desktop 目录里, 打开就直接登录, **不需要任何验证码**。

## 完整 5 步流程

### 1. 下载 Telegram Desktop
官网 https://desktop.telegram.org/ → 下载安装 (Windows / Mac / Linux 都支持)

### 2. 找到 tdata 目录位置
- **Windows**: `C:\Users\你的用户名\AppData\Roaming\Telegram Desktop\tdata\`
- **Mac**: `~/Library/Application Support/Telegram Desktop/tdata/`
- **Linux**: `~/.local/share/TelegramDesktop/tdata/`

### 3. 关掉 Telegram Desktop
完全退出 (任务管理器/活动监视器看下没有进程残留)

### 4. 替换 tdata 文件夹
- 删掉自己的 `tdata` 文件夹 (或重命名备份)
- 把卖家给的 `tdata` 文件夹整个拷进去

### 5. 打开 Telegram Desktop
- 直接进入聊天列表, 不需要任何验证码
- 完成登录

## 适用场景

- ✅ 怕走接码网址麻烦 / 接码网址过期
- ✅ 24 小时内反复登录失败 (FLOOD_WAIT)
- ✅ 卖家直接给的 tdata 包 (没给手机号)
- ✅ 跨电脑迁移 Telegram 账号

## 登录后必做安全清理

tdata = 卖家也有备份, 必须立刻:

1. **改 2FA 密码** ([见教程](change-2fa-clear-sessions.md))
2. **24h 后 Terminate Other Sessions**
3. **改 Telegram username** (跟卖家彻底切割)

## 常见报错

- **打开后还是要验证码**: tdata 损坏或版本不兼容, 找卖家补
- **闪退**: Telegram Desktop 版本太新/太旧, 换 v4.x 试试
- **登录后立刻被踢**: 卖家清了 session, 找客服补 tdata

---

**📚 完整教程**: [tgmaihao.com/jiaocheng/tdata-login](https://tgmaihao.com/jiaocheng/tdata-login)
**🛒 购买含 tdata 的 Telegram 老号**: [tgmaihao.com](https://tgmaihao.com)
**📢 Telegram 频道**: [@tgmaihao_com](https://t.me/tgmaihao_com)
