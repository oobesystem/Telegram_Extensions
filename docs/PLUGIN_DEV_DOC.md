# oobexpand 插件开发文档

> 面向开发者的完整、自包含指南。看完这一篇即可从零写出一个能改 Telegram 任意 UI / 功能 / 网络的插件。
>
> 对应宿主：Telegram Android 修改版（`oobe.telegram.oobexpand`，13.2.2）。
> 接口包：`oob-api.jar`。签名工具：`sign_extension.py`。市场仓库：`oobesystem/Telegram_Extensions`。

---

## 目录

1. [插件是什么](#1-插件是什么)
2. [能力边界](#2-能力边界)
3. [5 分钟快速开始](#3-5-分钟快速开始)
4. [.oobexpand 包格式](#4-oobexpand-包格式)
5. [manifest.json 全字段](#5-manifestjson-全字段)
6. [核心接口 API 参考](#6-核心接口-api-参考)
7. [Hook：拦任意方法](#7-hook拦任意方法)
8. [OobUI：改任意页面控件](#8-oobui改任意页面控件)
9. [OobHost：反射宿主任意类](#9-oobhost反射宿主任意类)
10. [资源与原生库](#10-资源与原生库)
11. [签名与分发](#11-签名与分发)
12. [调试与排错](#12-调试与排错)
13. [踩过的坑（必读）](#13-踩过的坑必读)
14. [完整示例：机场代理插件](#14-完整示例机场代理插件)

---

## 1. 插件是什么

插件是一个 **`.oobexpand` 文件**——本质是一个 ZIP 包 + 尾部 ECDSA 签名块，里面装：

- `manifest.json`：插件元信息（id/名称/版本/入口类/按钮/开关）
- `payload.dex`：你的 Java 代码编译成的 DEX
- `icon.png`（可选）：图标
- `assets/`、`lib/`（可选）：资源、原生库

宿主 App 在运行时校验签名 → 解压 → 用 `DexClassLoader` 加载 `payload.dex` → 反射实例化 `entry` 类 → 调用 `onLoad(Context, OobExtensionInfo)`。

**关键点**：插件 DEX 的父加载器就是 App 的 ClassLoader。所以插件和 Telegram 跑在**同一个进程、同一个虚拟机**里，可以：

- 反射访问任何宿主类（数据库、网络、设置、UI）
- 通过内置 Aliuhook 引擎 hook 任意 Java 方法（含 private）
- 直接读写宿主的 `SharedPreferences`、文件系统

---

## 2. 能力边界

| 能做 | 不能做 |
|---|---|
| 改任意页面 UI / 设置 / 按钮 / 菜单 | 访问其它 App 的私有数据（沙箱隔离） |
| hook 任意 Java 方法（改参数/返回值/拦截） | 系统级 hook（需要 root/Xposed 框架） |
| 拦消息、改发送消息内容 | 让插件脱离宿主进程独立运行 |
| 读写宿主 prefs/数据库/文件 | 热更新宿主代码（只能改插件自身） |
| 内置原生库（作为 so 加载） | 从 `files/` 直接 exec 二进制（SELinux 禁止，见 §10） |
| 起后台线程、网络请求 | 在主线程做网络请求（会抛异常） |

**稳定性**：插件崩了会带走整个 App；插件和宿主零隔离；无资源 ID（改 UI 只能用代码构造 View）。

---

## 3. 5 分钟快速开始

### 3.1 目录结构

```
my_plugin/
├── src/com/example/myplugin/MainExtension.java
├── manifest.json
├── icon.png
└── build.py
```

### 3.2 写代码

```java
package com.example.myplugin;

import android.content.Context;
import android.util.Log;
import org.telegram.messenger.oobexpand.OobExtension;
import org.telegram.messenger.oobexpand.OobExtensionInfo;

public final class MainExtension implements OobExtension {
    private static final String TAG = "OOBE-MyPlugin";

    @Override
    public void onLoad(Context ctx, OobExtensionInfo info) {
        Log.d(TAG, "onLoad OK id=" + info.id + " ver=" + info.version);
    }

    @Override
    public void onUnload() {
        Log.d(TAG, "onUnload");
    }
}
```

### 3.3 manifest.json

```json
{
  "id": "com.example.myplugin",
  "name": "我的插件",
  "version": "1.0.0",
  "author": "Me",
  "description": "第一个插件",
  "entry": "com.example.myplugin.MainExtension",
  "icon": "icon.png",
  "buttons": [],
  "switches": []
}
```

### 3.4 编译打包（build.py）

```python
#!/usr/bin/env python3
import os, subprocess, zipfile, hashlib
HERE = os.path.dirname(os.path.abspath(__file__))
ROOT = os.path.abspath(os.path.join(HERE, ".."))   # oobexpand-tools/
JAVAC = "/home/oobe/jdk17/bin/javac"
D8 = "/home/oobe/android-sdk/build-tools/36.0.0/d8"
AJAR = "/home/oobe/android-sdk/platforms/android-36/android.jar"
APIJAR = os.path.join(ROOT, "oob-api.jar")
SIGNER = os.path.join(ROOT, "sign_extension.py")
PRIV = os.path.join(ROOT, "keys", "oob_owner_private.pem")
PUB = os.path.join(ROOT, "keys", "oob_owner_public.pem")

subprocess.check_call([JAVAC, "-source", "8", "-target", "8", "-encoding", "UTF-8",
    "-cp", AJAR + ":" + APIJAR, "-d", HERE + "/classes",
    HERE + "/src/com/example/myplugin/MainExtension.java"])
subprocess.check_call([D8, "--lib", AJAR, "--classpath", APIJAR, "--min-api", "23",
    "--output", HERE + "/dexdir", HERE + "/classes/com/example/myplugin/MainExtension.class"])

with zipfile.ZipFile(HERE + "/unsigned.zip", "w") as z:
    z.write(HERE + "/manifest.json", "manifest.json", zipfile.ZIP_DEFLATED)
    z.write(HERE + "/icon.png", "icon.png", zipfile.ZIP_STORED)
    z.write(HERE + "/dexdir/classes.dex", "payload.dex", zipfile.ZIP_DEFLATED)

out = HERE + "/com.example.myplugin.oobexpand"
subprocess.check_call(["python3", SIGNER, "sign", HERE + "/unsigned.zip", PRIV, out])
subprocess.check_call(["python3", SIGNER, "verify", out, PUB])
print("SHA-256", hashlib.sha256(open(out, "rb").read()).hexdigest())
```

> **路径按实际改**：`android.jar`、`d8`、密钥路径以你本机为准。密钥用 `keys/oob_owner_private.pem` 签名会被识别为「受信任插件」（一次点击安装）；用 `oobexpand_dev_private.pem` 则是第三方（二次确认）。

### 3.5 安装测试

三种方式：

1. **App 内插件页** →「导入插件」选 `.oobexpand`
2. **发到 Telegram 聊天** → 点击文件
3. **在线市场**：推到 `oobesystem/Telegram_Extensions` 的 `plugins/` 并更新 `market.json`

安装后看日志：`adb logcat | grep OOBE-MyPlugin`。

---

## 4. .oobexpand 包格式

```
[ZIP 主体]
  ├── manifest.json     (必须，DEFLATED)
  ├── icon.png          (可选，STORED)
  ├── payload.dex       (必须，DEFLATED)
  ├── assets/...        (可选，安装时解压到插件私有目录)
  └── lib/<abi>/*.so    (可选，安装时解压)
[签名块]
  MAGIC  "OOEXPAND\0"       9 bytes
  version uint32 LE         4 bytes  (=1)
  payload_len uint64 LE     8 bytes
  sig_len uint32 LE         4 bytes
  signature (ECDSA P-256, DER over SHA-256(zip主体))
```

签名块**追加在 ZIP EOCD 之后**，所以任何标准 zip 工具都能解开主体（尾部签名块会被忽略）。校验时取 `data[:eocd+22+comment_len]` 作为被签名的 ZIP 主体。

---

## 5. manifest.json 全字段

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | String | 唯一标识，建议反域名 `com.xxx.yyy` |
| `name` | String | 显示名称 |
| `version` | String | 版本号（市场更新判断用） |
| `author` | String | 作者 |
| `description` | String | 简介 |
| `entry` | String | 入口类全名（实现 `OobExtension`） |
| `icon` | String | 包内图标路径 |
| `minAppVersion` | int | 最低宿主版本（可选） |
| `buttons` | Array | `[{"id":"...","title":"..."}]`，显示在插件详情页 |
| `switches` | Array | `[{"id":"...","title":"...","defaultValue":false}]` |

按钮点击 → `onHook("plugin_item_click", buttonId)`；开关变化 → `onConfigChanged(switchId, value)`。

---

## 6. 核心接口 API 参考

以下签名从 `oob-api.jar` 用 `javap` 提取，准确可靠。

### 6.1 `OobExtension`（必须实现）

```java
public interface OobExtension {
    void onLoad(android.content.Context ctx, OobExtensionInfo info);
    void onUnload();
}
```

### 6.2 `OobExtensionInfo`

```java
public String id, name, version, author, description, entry, icon;
public int minAppVersion;
public final List<Button> buttons;
public final List<Switch> switches;
String displayName();
// Button: public String id, title;
// Switch: public String id, title; public boolean defaultValue;
```

### 6.3 `OobHook`（拦任意方法）

```java
public final class OobHook {
    static boolean isAvailable();                                  // hook 引擎是否加载
    static Handle hookMethod(Method m, Callback cb);
    static Handle findAndHookMethod(String cls, String name, Class<?>[] params, Callback cb);
    static Handle findAndHookMethod(Class<?> cls, String name, Class<?>[] params, Callback cb);
    static Handle hookFirstMethod(String cls, String name, Callback cb);  // 按方法名 hook 第一个匹配
    static Object hookAllMethods(String cls, String name, Callback cb);
    static Object invokeOriginal(Method m, Object obj, Object... args) throws Throwable;
    static void disableHiddenApiRestrictions();
}
// Callback（interface，两个方法都要实现）:
//   void before(Param p);   void after(Param p);
// Param:
//   public final Member method; public Object thisObject; public Object[] args;
//   Object getResult(); void setResult(Object);
//   Throwable getThrowable(); void setThrowable(Throwable); boolean hasThrowable();
// Handle: void unhook();
```

**语义**：`before` 里改 `p.args[i]` 会改传给原方法的参数；`after` 里 `p.setResult(x)` 会改返回值。要提前返回并跳过原方法，用 `setResult` + 抛标记（详见 §7）。

### 6.4 `OobHost`（反射宿主任意类）

```java
public final class OobHost {
    static Context context();
    static void runOnUIThread(Runnable r);
    static void toast(CharSequence s);  static void toastLong(CharSequence s);
    static Class<?> findClass(String name);
    static Object invoke(Object target, String method, Object... args); // target=Class 调静态，实例调实例
    static Object field(Object target, String name);                    // target=Class 取静态字段
    static boolean setField(Object target, String name, Object value);
    static String nameOf(Object obj);
}
```

`invoke`/`field`/`setField` 按参数个数匹配 public + declared 方法，沿父类链查找。

### 6.5 `OobUI`（改任意 UI）

```java
public final class OobUI {
    static Handle hook(String cls, String name, Class<?>[] params, Callback cb);
    static Handle hookFirst(String cls, String name, Callback cb);
    static Object hookAll(String cls, String name, Callback cb);
    static Handle onActivityCreate(ActivityCallback cb);
    static Handle onActivityCreate(String cls, ActivityCallback cb);
    static FrameLayout contentView(Activity a);
    static Handle onFragmentViewCreated(FragmentCallback cb);           // 所有页面
    static Handle onFragmentViewCreatedViaOnViewCreated(FragmentCallback cb);
    static Handle onFragmentViewCreated(String cls, FragmentCallback cb); // 指定页面

    static View findByIdName(View root, String idName);
    static View findByClass(View root, String clsName);
    static List<View> findAllByClass(View root, String clsName);
    static CharSequence text(View v);       static void text(View v, CharSequence s);
    static void visible(View v, boolean show);
    static void onClick(View v, Runnable r);
    static void addView(ViewGroup parent, View child);
    static void addView(ViewGroup parent, View child, int index);
    static void removeView(View v);
    static ViewGroup parent(View v);
    static TextView textView(Context c, CharSequence s, int sizeDp);
    static Button button(Context c, CharSequence s, Runnable onClick);
    static LinearLayout vertical(Context c);
    static View divider(Context c, int color);
    static SharedPreferences prefs(String name);
    static Object hostStatic(String cls, String field);
    static boolean hostStatic(String cls, String field, Object value);
    static int dp(float value);
    static void runUI(Runnable r);
    static void toast(CharSequence s);
}
// FragmentCallback: void onViewCreated(Object fragment, View view);
// ActivityCallback:  void onCreate(Activity activity, Bundle savedInstanceState);
```

### 6.6 `OobExtensionManager`（宿主侧）

```java
static OobExtensionManager getInstance();
Context appContext();
List<OobExtensionInfo> installed();
boolean isEnabled(String id);
boolean getSwitchValue(String pluginId, String switchId, boolean def);
void setSwitchValue(String pluginId, String switchId, boolean value);
void reload();
File getAssetsDir(String pluginId);
void loadNativeLibrary(String pluginId, String simpleName);
// 事件分发（宿主在关键路径调用）:
static CharSequence dispatchSendText(long dialogId, CharSequence text, Object chatActivity);
static CharSequence dispatchSendCaption(long dialogId, CharSequence text);
static void dispatchChatOpened(long dialogId, Object chatActivity);
static List<Object> dispatchCollectItems(String context);   // context="settings" 等
static List<Object> dispatchHook(String action, Object payload);
```

---

## 7. Hook：拦任意方法

### 7.1 三层 hook 能力

| 层 | 方式 | 需要 |
|---|---|---|
| ① 事件分发 | 实现 `onSendText`/`onMessage`/`onHook` 等回调 | 无（宿主已埋点） |
| ② 替换 listener/delegate | 反射 set 一个 `Proxy` 对象 | 无 |
| ③ 字节码级 hook | `OobHook` / `OobUI.hook*` | 宿主内置 Aliuhook 引擎 |

### 7.2 完整 hook 示例（改参数 + 改返回值）

```java
OobHook.Callback cb = new OobHook.Callback() {
    @Override public void before(OobHook.Param p) {
        Log.d(TAG, "before args=" + java.util.Arrays.toString(p.args));
        p.args[0] = "modified";                    // 改入参
    }
    @Override public void after(OobHook.Param p) {
        Log.d(TAG, "after result=" + p.getResult());
        p.setResult("returned-by-hook");           // 改返回值
    }
};
OobHook.Handle h = OobUI.hookFirst("com.example.Target", "secretMethod", cb);
// 记得在 onUnload 里 h.unhook();
```

**坑**：`OobHook.Callback` 是 interface，`before` 和 `after` **两个方法都必须实现**，否则编译失败。

### 7.3 hook private 方法 / 精确签名

```java
// 按精确签名（含重载）
OobHook.findAndHookMethod("org.telegram.messenger.SharedConfig", "loadProxyList",
    new Class<?>[0], cb);

// 按方法名 hook 第一个匹配（适合无重载）
OobHook.hookFirstMethod("org.telegram.ui.ProxyListActivity", "checkProxyList", cb);
```

### 7.4 事件分发回调（无需 hook 引擎）

`OobExtension` 还支持这些可选回调（宿主在关键路径调用）：

```java
CharSequence onSendText(long dialogId, CharSequence text);
CharSequence onSendCaption(long dialogId, CharSequence text);
void onChatOpened(long dialogId, Object chatActivity);
void onMessage(Object messageObject);
void onButtonClick(String buttonId);
void onConfigChanged(String switchId, boolean value);
void onHook(String action, Object payload);
List<Object> onCollectItems(String context);
```

---

## 8. OobUI：改任意页面控件

### 8.1 关键前提：Telegram 的"页面"是 BaseFragment

Telegram 的页面（设置、代理列表、聊天……）**不是 Activity**，而是 `org.telegram.ui.ActionBar.BaseFragment`。所有页面都经过统一漏斗：

```
BaseFragment.performCreateView(Context) → createView() → onViewCreated(view) → return view
```

所以 hook `BaseFragment.performCreateView`，在 `after` 里拿 `p.getResult()`（就是页面根 View），即可注入/修改任意控件。

### 8.2 识别页面 + 注入控件

```java
OobUI.onFragmentViewCreated(new OobUI.FragmentCallback() {
    @Override public void onViewCreated(Object fragment, View view) {
        String name = fragment.getClass().getName();
        if (!name.endsWith(".ProxyListActivity")) return;   // 只处理代理页
        ViewGroup group = (ViewGroup) view;

        TextView banner = OobUI.textView(ctx, "插件注入的标题", 16);
        LinearLayout panel = OobUI.vertical(ctx);
        panel.addView(banner);
        panel.addView(OobUI.button(ctx, "点我", new Runnable() {
            public void run() { OobUI.toast("按钮生效"); }
        }));

        // 幂等：先查 tag，避免重复注入
        if (group.findViewWithTag("MY_TAG") == null) {
            panel.setTag("MY_TAG");
            panel.setClickable(true);
            panel.setElevation(100f);
            // 必须追加到末尾 + bringToFront，否则触摸被宿主的 RecyclerView 吞掉
            group.addView(panel, group.getChildCount());
            panel.bringToFront();
        }
    }
});
```

### 8.3 触摸穿透（必读）

**往 FrameLayout 顶部 addView 一个面板，视觉在上方但点击会穿透到下面的 RecyclerView。** 四件套修复：

```java
panel.setClickable(true);
panel.setElevation(100f);
group.addView(panel, group.getChildCount());  // 追加末尾 = 最后绘制 = 先拿到触摸
panel.bringToFront();
```

### 8.4 修改官方已有控件（而非覆盖）

要"改官方控件"而不是盖一层新页面，做法是 hook 官方 cell 的方法：

```java
// 官方代理行的 setProxy() 会把地址写成 "address:port"，hook after 改成节点名
OobUI.hookFirst("org.telegram.ui.ProxyListActivity$TextDetailProxyCell", "setProxy",
    new OobHook.Callback() {
        public void before(OobHook.Param p) {}
        public void after(OobHook.Param p) {
            Object info = p.args[0];                       // SharedConfig.ProxyInfo
            String secret = (String) OobHost.invoke(OobHost.invoke(info, "getSettings"), "getSecret");
            if (secret != null && secret.startsWith("XRAY|")) {
                View tv = (View) OobHost.field(p.thisObject, "textView");
                OobUI.text(tv, "我的机场节点 (VLESS)");
            }
        }
    });
```

**让节点像官方 MTPROTO 节点一样原生连接**：注入的 `ProxyInfo` 用真正的本地 SOCKS5 settings（`127.0.0.1:<本地端口>`），节点标识藏在 `user` 字段。这样官方 `checkProxyList` 能探真实 ping、`updateStatus` 原生渲染、点击走原生 `setProxySettings`——完全复刻原生节点效果，无需自定义 toast/状态文案。

---

## 9. OobHost：反射宿主任意类

```java
// 读静态字段
Object proxyList = OobHost.field(OobHost.findClass("org.telegram.messenger.SharedConfig"), "proxyList");

// 调实例方法
Object settings = OobHost.invoke(proxyInfo, "getSettings");

// 调静态方法
OobHost.invoke(OobHost.findClass("org.telegram.messenger.SharedConfig"), "saveProxyList");

// 写字段
OobHost.setField(proxyInfo, "ping", 123L);
```

`invoke` 按**参数个数**匹配方法（public + declared），所以重载要注意。要拿精确方法用 `findClass(cls).getDeclaredMethod(...)` 配合 `OobHook.hookMethod`。

---

## 10. 资源与原生库

### 10.1 assets/

包内 `assets/` 会在安装时解压到插件私有目录 `<filesDir>/oobexpand/<pluginId>/assets/`。用：

```java
File assetDir = OobExtensionManager.getInstance().getAssetsDir(info.id);
File f = new File(assetDir, "hello.txt");
```

### 10.2 原生库 so

普通 App **不能从 `files/` 目录 exec 二进制**（SELinux `execute_no_trans` denied，chmod 0755 无效）。两种合法方式：

1. **作为 JNI 库加载**：包内 `lib/<abi>/libxxx.so` 解压后，用 `OobExtensionManager.getInstance().loadNativeLibrary(info.id, "xxx")` → 内部 `System.load` 绝对路径。
2. **需要 exec 的 ELF**（如 xray）：作为 `libxray.so` 注入**宿主 APK** 的 `lib/arm64-v8a/`，安装后落在 `nativeLibraryDir`（context=`apk_data_file`，允许 exec）。这是 v2rayNG/Clash 同款做法。

```java
// 优先用宿主的 nativeLibraryDir
File bin = new File(ctx.getApplicationInfo().nativeLibraryDir, "libxray.so");
```

### 10.3 原生进程的 DNS 坑（重要）

fork 出的 native 进程（如 Xray）Go resolver 读 `/etc/resolv.conf` 可能拿到 `[::1]:53`（无监听）→ 域名解析失败 `lookup xxx on [::1]:53: connection refused`。加 `dns` 配置也无效（某些 outbound 走 Go 系统 resolver）。

**解法**：在 Java 层（resolver 正常）预解析域名为 IPv4，写进配置的 address，原域名保留作 SNI：

```java
InetAddress ip = InetAddress.getAllByName(host)[0];
// address = 字面 IP；sni = 原 host
```

---

## 11. 签名与分发

### 11.1 签名工具

```bash
# 签名
python3 sign_extension.py sign unsigned.zip keys/oob_owner_private.pem out.oobexpand
# 校验（VALID → exit 0）
python3 sign_extension.py verify out.oobexpand keys/oob_owner_public.pem
```

- `oob_owner_private.pem`：**受信任签名**，App 提示「这是一个受信任的插件，可以直接安装」
- `oobexpand_dev_private.pem`：第三方签名，二次确认

### 11.2 市场仓库

市场在 `oobesystem/Telegram_Extensions`：

```
market.json                          # {"plugins":[{id,name,version,author,description,icon,package}]}
plugins/<pluginId>.oobexpand         # 插件包
icons/<name>.png                     # 图标
```

用 GitHub contents API PUT（小文件）或 git push（>20MB 大文件，contents API 会 422）。推送 token 走环境变量，勿硬编码。

---

## 12. 调试与排错

### 12.1 看日志

```bash
adb logcat | grep -i OOBE
adb logcat -d | grep -iE 'oobexpand|aliuhook|FATAL'
```

### 12.2 `onLoad` 没执行？排查顺序

1. 签名对不对：`sign_extension.py verify`
2. `entry` 类全名对不对，是否 `implements OobExtension`
3. manifest 是否被宿主识别（插件页能看到？）
4. dex 是否合法（`payload.dex` 名字不能在宿主 dex 里冲突）
5. 看 logcat 有没有 `Attempt to load writable dex file`（无害警告）或真正的异常

### 12.3 真机部署（绕过图形安装）

对已 root 或 `run-as` 可用的调试机，可直接写私有目录：

```bash
# 剥掉签名块
python3 -c "
d=open('plug.oobexpand','rb').read(); e=d.rfind(b'PK\x05\x06'); cl=int.from_bytes(d[e+20:e+22],'little')
open('plug.zip','wb').write(d[:e+22+cl])"
adb push plug.zip /data/local/tmp/
adb shell run-as oobe.telegram.oobexpand sh -c '
  mkdir -p files/oobexpand/<id>/assets
  cd files/oobexpand/<id> && cp /data/local/tmp/plug.zip . && unzip -o plug.zip'
# 再写 shared_prefs/oobexpand.xml 的 extensions 数组追加 manifest
adb shell am force-stop oobe.telegram.oobexpand
adb shell monkey -p oobe.telegram.oobexpand -c android.intent.category.LAUNCHER 1
```

---

## 13. 踩过的坑（必读）

| # | 坑 | 正解 |
|---|---|---|
| 1 | **注入 dex 命名**：`classes1.dex` 是非法 multidex 名，运行时静默忽略 | 注入 dex 必须从宿主最大索引 +1 连续命名（`classes2.dex`, `classes3.dex`…） |
| 2 | **触摸穿透**：顶部 addView 的面板点击穿透到 RecyclerView | `setClickable(true)` + `setElevation(100f)` + `addView(末尾)` + `bringToFront()` |
| 3 | **Callback 只实现一个方法**：编译失败 | `OobHook.Callback` 是 interface，`before`+`after` 都要实现 |
| 4 | **主线程网络请求**：导入订阅必失败 | 所有网络/阻塞调用包进 `new Thread(...)`，UI 回调用 `OobUI.runUI` |
| 5 | **APK 里注入 native so 的 DNS**：域名解析走 `[::1]:53` | Java 层预解析 IP 写 config，域名留作 SNI |
| 6 | **Reality 配置格式**：`security:"tls"` + `tlsSettings.security:"reality"` 无效 | `security:"reality"` + `realitySettings{...}` |
| 7 | **输入框看不见字**：`textColorPrimary` 在浅色对话框成白字 | 固定 `setTextColor(0xFF1A1A1A)` |
| 8 | **从 `files/` exec 二进制**：SELinux 拒绝 | 作为 JNI so 注入宿主 `nativeLibraryDir` |
| 9 | **官方 row 索引连续区间**：插入行会错位 | hook `getItemCount()+2` 在末尾追加，不动官方 `[proxyStartRow, proxyEndRow)` |
| 10 | **幂等**：每次进页面重复注入 | 用 `View.setTag` + `findViewWithTag` 查重；hook 在 `onUnload` 里 `unhook()` |
| 11 | **inject 的 View 名字冲突**：宿主已有同名类 | 注入 dex 不要重复定义宿主已有类（如 `XposedBridge` 由宿主提供） |
| 12 | **`setTextAndCheck` 参数**：3 参不是 4 参 | `TextCheckCell.setTextAndCheck(CharSequence, boolean, boolean)` |

---

## 14. 完整示例：机场代理插件

仓库内 `plugins/airport/` 是一个生产级参考实现，展示本文档绝大多数能力：

- **改官方控件**：把机场节点作为官方 `ProxyInfo` 注入 `SharedConfig.proxyList`，hook `TextDetailProxyCell.setProxy` 改标题，连接效果与 MTPROTO 节点完全一致（官方原生 "已连接, Ping: N"）
- **追加官方行**：hook `ListAdapter` 追加「导入订阅」「VPN 开启时停用代理」两行
- **添加代理页改协议**：`ProxyAddHook` 插 VLESS/VMess/SS/HY2/Trojan 五个 RadioCell
- **删除内嵌官方**：节点即官方 ProxyInfo，走官方多选删除对话框
- **内置 Xray**：作为 `libxray.so` 注入宿主，插件仅 172KB
- **DNS 预解析 + Reality 格式修复**：见 §10.3 / 坑 #5 #6

关键文件：

```
plugins/airport/
├── src/com/oobe/airport/
│   ├── MainExtension.java        # 入口 + 官方控件 hook
│   ├── ProxyAddHook.java         # 添加页 5 协议
│   ├── XrayConfig.java           # Xray 配置（含 IP 预解析）
│   ├── XrayController.java       # 进程管理
│   ├── NodeParser.java / NodeStore.java / UiHelper.java / ...
├── manifest.json
├── build.py                      # 一键编译签名（精简版）
└── com.oobe.airport.oobexpand     # 产物 176KB
```

---

## 相关文件

| 文件 | 用途 |
|---|---|
| `oob-api.jar` | 编译期接口包（本文所有 API） |
| `sign_extension.py` | 签名/校验工具 |
| `inject_apk.py` | 把 hook 引擎 + native so 注入宿主 APK |
| `hook-engine/` | OobUI/OobHook 门面源码 + hook-facade.dex 构建脚本 |
| `EXTENSION_DEV_GUIDE.md` | 更深入的开发者指南（历史文档） |
| `BUILD.md` | 宿主改造 + 各轮迭代记录 |
| `README.md` | 项目总览 |

> 用 `javap -cp oob-api.jar org.telegram.messenger.oobexpand.<类>` 可随时核对最新签名（用全路径 `/home/oobe/jdk17/bin/javap`）。
