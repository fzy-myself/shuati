# 刷题助手 · APK 打包说明

本目录是「刷题助手」的 **Android 打包工程**（基于 Capacitor，网页应用 `www/index.html` 就是软件本体）。

> 为什么需要额外打包？网页版（`www/index.html`）本身就能在手机浏览器用。APK 只是把它封装成独立的安卓安装包，装好后像原生 App 一样从桌面图标打开。

---

## 方式一：本地打包（推荐给懂开发的人）

### 环境要求
- Node.js ≥ 20
- JDK ≥ 17（Capacitor 7 建议 JDK 21）
- Android Studio（自带 Android SDK + Gradle），或手动装 Android SDK 命令行工具

### 步骤
```bash
# 1. 进入本目录
cd 刷题助手-apk

# 2. 安装依赖
npm install

# 3. 生成安卓工程（首次）
npx cap add android

# 4. 生成各尺寸图标（首次，可选）
npx capacitor-assets generate --android

# 5. 同步网页到安卓工程
npx cap sync android

# 6. 构建 APK（debug 版，可直接安装）
cd android
gradlew assembleDebug
```

生成的 APK 在：
```
android/app/build/outputs/apk/debug/app-debug.apk
```

把它发到手机安装即可（需允许「安装未知来源应用」）。

> 想要发布用的正式签名 APK，用 Android Studio 打开 `android` 目录，菜单 **Build → Generate Signed App Bundle / APK**。

---

## 方式二：云端自动打包（无需本地环境，推荐）

用 GitHub Actions 在云端免费构建，本目录已附带工作流文件 `.github/workflows/build-apk.yml`。

1. 注册一个 [GitHub](https://github.com) 账号。
2. 新建仓库，把本目录（`刷题助手-apk`）里所有文件上传进去。
3. 推送后，GitHub 会自动开始构建（在仓库 **Actions** 页可见）。
4. 构建完成后，在 Actions 页下载产物 **`刷题助手-debug.apk`**。

---

## 目录结构
```
刷题助手-apk/
├── www/index.html        ← 软件本体（网页版，可直接浏览器打开）
├── resources/icon.png    ← 应用图标源图（1024×1024）
├── capacitor.config.json ← 应用配置（appId、应用名「刷题助手」）
├── package.json          ← 依赖清单
├── .github/workflows/    ← 云端打包工作流
└── README.md
```

---

## 关于「后续刷其他科目」

软件本身是**通用刷题工具**，不限科目：
- 内置了「毛中特概论」9 套题库（205 题）；
- 想刷其他科目，点 **导入题目**，选 `.docx` / `.pdf` / `.txt` 或粘贴文本，软件会自动识别题目并让你选择「放入哪个题库」；
- 也可以 **新建题库**、给题库改名、删除，自由组织不同科目。

更多功能见 `www` 旁的《使用说明》。
