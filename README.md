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
