# 背多分

一个极简的 Android 刷题 App。**不含任何题库内容** —— 题库由使用者自行导入。

> 为什么开源但不开题库：这个项目最初是为朋友的课程复习做的，
> 题库是她的课程材料，不适合公开。所以仓库里只有代码，
> `bank.js`（题库数据）由 APK 内置提供，绝不进公开仓库。

---

## 它是什么

- 单 Activity + WebView，界面全部是原生 HTML/CSS/JS，**没有框架、没有构建步骤**
- 体积小（APK 约 2.5 MB），冷启动快
- 数据全存本地 `localStorage`，不联网、不上传
- 支持 6 套主题（3 浅 3 深）、错题本、统计、试卷分类、自动备份
- 热更新：只更新网页层代码，不需要重装 APK

## 目录结构

```
02_Android工程/build/app/src/main/
├── java/com/hx252/quiz/
│   ├── MainActivity.java      单 Activity，装 WebView
│   ├── WebAssets.java         热更新管理（下载/校验/解压/切换）
│   └── SemVer.java            三段式版本号
└── assets/www/                网页层（开源的部分）
    ├── index.html
    ├── app.css                token 化的样式，6 套主题
    ├── bank.js                ⚠️ 题库数据 —— 不在本仓库，见下
    └── js/
        ├── core/              storage / dom / router / theme / notice / imported
        ├── model/             bank / quiz / organize / importer
        └── views/             home / overview / practice / wrong / stats / ...
```

## 关于 bank.js

`assets/www/bank.js` 是题库数据文件，**不包含在本仓库中**。

它的格式：

```js
window.BANK = {
  title: '题库名字',
  version: 'v01',
  papers: [
    {
      id: 1,
      name: '第一套',
      questions: [
        { no: 1, type: '单选', stem: '题干', options: [{ key: 'A', text: '选项' }], answer: 'B', score: 2 }
      ]
    }
  ]
};
```

题型支持：`单选` / `多选` / `判断` / `填空` / `连线`。

想跑起来的话，自己准备一份 `bank.js` 放进 `assets/www/` 即可。
也可以直接用 App 里的「导入试卷」功能导入 JSON。

## 自己编译

需要 Android SDK（targetSdk 34）、JDK 17、Gradle。

```bash
cd 02_Android工程/build
# 写 local.properties: sdk.dir=<你的 SDK 路径>
gradle assembleRelease
```

> **注意**：Gradle 不支持非 ASCII 路径。如果项目路径含中文，先把 `app/`
> 复制到一个纯英文路径再编译。

release 用的是 debug 签名（个人自用项目，不上架应用商店）。
如果要正式发布，请自己生成 keystore 并替换 `build.gradle` 里的 `signingConfigs`。

## 热更新机制

```
App 启动
  → 并行拉取 3 个源的 manifest.json（raw / jsDelivr / gh-proxy）
  → 取最大版本号（容忍某个源 CDN 缓存过期）
  → 比本地版本新就下载 www-<版本>.zip
  → 解压到 filesDir/www/<版本>/
  → 先把 assets/www 整个铺一遍，再用 zip 覆盖   ← 关键
  → 写 SharedPreferences 指针，下次启动生效
```

**为什么解压前要铺一遍 assets**：热更新是「整套 www 替换」，
如果 zip 里缺某个文件（比如 `bank.js`），直接解压会导致那个文件不存在、页面白屏。
先铺内置资源再覆盖，缺的文件就保留 APK 内置版本。

相关代码：`WebAssets.copyAssetTree()`。

## 已知限制

- **热更新不能更新题库**。题库在 APK 里，改题库必须重发 APK。
- **强杀 App 会丢主题选择**。WebView 的 `localStorage` 是异步落盘的，
  点完主题立刻划掉后台可能没写进去。做题记录不受影响（每题都写）。
- 数据只在本地。换手机、清除应用数据都会丢，除非手动导出备份。

## License

MIT
