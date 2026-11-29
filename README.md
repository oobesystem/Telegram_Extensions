# Telegram_Extensions

oobexpand 插件市场清单仓库。

## 目录结构

- `market.json` —— 插件清单（App 加载这个）
- `plugins/` —— .oobexpand 插件包
- `icons/` —— 插件图标
- `docs/PLUGIN_DEV_DOC.md` —— **完整插件开发文档**（从零写插件、API 参考、hook/UI 改造、踩坑）

## 📖 插件开发文档

想自己写插件？看这里：[docs/PLUGIN_DEV_DOC.md](docs/PLUGIN_DEV_DOC.md)

涵盖：`.oobexpand` 包格式、manifest 字段、全部 API 签名、hook 任意方法、改任意 UI 控件、原生库/DNS 坑、签名分发、真机调试、12 条必读踩坑，以及生产级参考实现（机场代理插件）剖析。

## 添加插件

1. 在 `plugins/` 放一个用签名工具签过名的 .oobexpand 包。
2. 在 `icons/` 放一张 PNG 图标。
3. 在 `market.json` 的 `plugins` 数组里加一项（id/name/version/author/description/icon/package）。

## 已上架插件

- `com.oobe.airport` —— 机场代理 · Xray（v1.0.3，176KB）：直接改造官方代理页控件，节点作为官方原生代理行显示，支持 VLESS/VMess/SS/Hysteria2/Trojan，导入订阅、VPN 联动、内置 Xray-core。需含 libxray.so 的宿主 APK。
