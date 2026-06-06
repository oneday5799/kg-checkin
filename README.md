# KG-Checkin

酷狗音乐概念版（lite）自动签到脚本，基于 [KuGouMusicApi](https://github.com/MakcRe/KuGouMusicApi)。

## 功能

- **二维码登录** — `qrcodeLogin.js`：扫码获取 Token，凭据保存到本地文件
- **每日签到** — `main.js`：自动听歌 + 观看广告领 VIP（每日最多 8 天）
- **Token 自动刷新** — 签到前自动注册设备并刷新登录凭据
- **VIP 续期** — 每次签到累计 VIP 天数，到期前可持续续期

## 快速开始

### 1. 安装依赖

```bash
npm install
```

### 2. 扫码登录

```bash
node qrcodeLogin.js
```

终端会显示二维码和 Data URL（可复制到浏览器查看清晰大图）。打开酷狗音乐 APP 扫码授权。

登录成功后会在当前目录生成 `kg_token.json`，包含 Token、用户 ID、设备标识等信息。

### 3. 每日签到

```bash
node main.js
```

自动完成：设备注册 → Token 刷新 → 听歌上报 → 观看广告领 VIP（最多 8 次）→ 查询 VIP 状态。

## 项目结构

```
kg-checkin/
├── api/              # KuGouMusicApi 模块（签名加密、API 封装）
├── qrcodeLogin.js    # 二维码登录脚本
├── main.js           # 每日签到脚本
├── kg_token.json     # 登录凭据（自动生成，已加入 .gitignore）
├── package.json
└── .gitignore
```

## 定时任务

建议配合系统定时任务每日执行，例如 Linux crontab：

```bash
# 每天 09:00 执行签到
0 9 * * * cd /path/to/kg-checkin && node main.js
```

## 许可证

[MIT](LICENSE)
