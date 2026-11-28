# Telegram_Extensions

oobexpand 插件市场清单仓库。

## 目录结构

- `market.json` —— 插件清单（App 加载这个）
- `icons/` —— 插件图标
- `plugins/` —— .oobexpand 插件包

## 添加插件

1. 在 `plugins/` 放一个 .oobexpand 包（用签名工具签名）。
2. 在 `icons/` 放一张 192x192 的 PNG 图标。
3. 在 `market.json` 的 `plugins` 数组里加一项。

## 已上架插件

- `com.example.myexpand` —— 示例插件
- `com.oobe.replace12` —— 数字替换 1→2
- `com.oobe.verify` —— Hook 验证插件（需 v4 宿主）
- `com.oobe.xrayproxy` —— Xray 代理（44MB，五协议 SOCKS5，需 v4 宿主）
- `com.oobe.proxyenhance` —— 代理页增强：纯插件改写官方代理 UI（注入横幅/按钮、hook 私有方法、改标题），宿主 APK 无需改动，需 v5 宿主
