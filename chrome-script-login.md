---
title: 用 Chrome 浏览器脚本文件登入 Telegram 网页版 (仅限电脑)
description: scriptLogin.txt 是网页版 tdata, 注入 Chrome 控制台直接登录 Telegram Web
---

# 用 Chrome 浏览器脚本文件登入 Telegram 网页版 (仅限电脑)

> 📌 **[完整版含 5 步操作截图 + 安全清理流程 → tgmaihao.com/jiaocheng/chrome-script-login](https://tgmaihao.com/jiaocheng/chrome-script-login)**

`scriptLogin.txt` 是一段 Telegram Web 的 localStorage JavaScript 注入代码 — 相当于网页版的 tdata, 在 Chrome 控制台粘贴执行后**直接登录, 不需要验证码**。仅限电脑端使用。

## 5 步登录

1. **Chrome 打开** `https://web.telegram.org/k/`
2. **F12 → Console** (开发者工具控制台)
3. **打开卖家给的 scriptLogin.txt** → 全选复制内容
4. **粘贴到 Console → 回车执行**
5. **F5 刷新页面** → 自动登录, 直接进入聊天列表

## 适用场景

- 不想走接码网址流程
- 接码网址已过期 (24 小时冷却)
- 客户给的就是 scriptLogin.txt 文件 (没给手机号)
- 临时电脑使用 Telegram Web (无需绑定手机)

## 登录后必做安全清理

scriptLogin = 卖家也能进, 必须立刻:

1. **改 2FA 密码** ([见教程](change-2fa-clear-sessions.md))
2. **Terminate Other Sessions** (24h 冷却后)
3. **清理 Recent Logins** (Settings → Privacy → Active Sessions)

## 常见报错

- 控制台执行后页面报错: scriptLogin.txt 损坏或过期, 找卖家补
- F5 后没自动登录: localStorage 注入失败, 清浏览器缓存重试
- 登录后立刻被踢: 该 session 已被 Terminate, 找卖家重发

---

**📚 完整教程**: [tgmaihao.com/jiaocheng/chrome-script-login](https://tgmaihao.com/jiaocheng/chrome-script-login)
**🛒 购买含 scriptLogin.txt 的 Telegram 老号**: [tgmaihao.com](https://tgmaihao.com)
**📢 Telegram 频道**: [@tgmaihao_com](https://t.me/tgmaihao_com)
