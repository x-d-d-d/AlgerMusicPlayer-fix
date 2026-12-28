> [!IMPORTANT]
> **本仓库是基于开源项目 [AlgerMusicPlayer](https://github.com/algerkong/AlgerMusicPlayer)（作者：Alger，MIT License）v5.1.0 源码修改的非官方版本，不是上游官方仓库。**
> 本仓库只针对「切歌卡顿 / 切歌后长时间无声」问题做了少量修复，其余功能与上游 v5.1.0 一致；最新版本、完整发布包与问题反馈请前往上游仓库。

## 本仓库相对上游 v5.1.0 的修改

### 问题背景

在部分网络环境下切歌时会长时间卡住（上一首已停、下一首不响），定位到两类原因：

1. **接口被风控**：`src/renderer/api/music.ts` 的 `getMusicUrl` 调用网易 `/song/url/v1` 时未指定加密方式，本地 API 默认走 eapi，被返回 `HTTP 400 / code -460（检测到您的网络环境存在风险）`，取不到地址后只能回退到 `unblock` 备用音源重试，耗时可达十几秒甚至失败。上游已在提交 [`a480bcf`](https://github.com/algerkong/AlgerMusicPlayer/commit/a480bcf) 修复（v5.1.0 尚未包含）。
2. **缺少超时兜底**：封面取色、Howler 音频预加载、歌词/背景色加载均无超时，网络或 CDN 挂起时会无限等待。

### 改动列表

| 文件 | 改动 |
| --- | --- |
| `src/renderer/api/music.ts` | `/song/url/v1` 请求增加 `crypto: 'weapi'`（对齐上游 `a480bcf`，规避 -460 风控） |
| `src/renderer/utils/linearColor.ts` | `getImagePrimaryColor` 增加 2 秒超时，超时后清理图片请求 |
| `src/renderer/services/preloadService.ts` | `_createSound`（Howler 预加载）增加 15 秒超时，超时后 `unload` |
| `src/renderer/store/modules/playerCore.ts` | `handlePlayMusic` 中歌词/背景色最多等待 3 秒，超时用空数据继续取 URL 并播放 |

### 实测对比（Windows）

| 项目 | 上游 v5.1.0 | 本仓库修改版 |
| --- | --- | --- |
| `/song/url/v1` | 400 `-460` → 转 unblock 约 10 秒后失败 | 200，0.1~0.3 秒返回完整直链 |
| 连续切歌 | 每首卡 10 秒以上 | 每首约 1.6~2 秒开始播放 |

修改在 TypeScript 源码上完成；自行打包可参考上游方式：`npm install` 后执行 `npm run build:win`（或 `npm run dev` 开发调试）。

---

（以下为上游 README 原文）

<h2 align="center">🎵 Alger Music Player</h2>
<div align="center">
<div align="center">
  <a href="https://github.com/algerkong/AlgerMusicPlayer/stargazers">
    <img src="https://img.shields.io/github/stars/algerkong/AlgerMusicPlayer?style=for-the-badge&logo=github&label=Stars&logoColor=white&color=22c55e" alt="GitHub stars">
  </a>
  <a href="https://github.com/algerkong/AlgerMusicPlayer/releases">
    <img src="https://img.shields.io/github/v/release/algerkong/AlgerMusicPlayer?style=for-the-badge&logo=github&label=Release&logoColor=white&color=1a67af" alt="GitHub release">
  </a>
  <a href="https://pd.qq.com/s/cs056n33q?b=5">
    <img src="https://img.shields.io/badge/QQ频道-algermusic-blue?style=for-the-badge&color=yellow" alt="加入频道">
  </a>
  <a href="https://t.me/+9efsKRuvKBk2NWVl">
    <img src="https://img.shields.io/badge/AlgerMusic-blue?style=for-the-badge&logo=telegram&logoColor=white&label=Telegram" alt="Telegram">
  </a>
   <a href="https://donate.alger.fun/">
    <img src="https://img.shields.io/badge/%E9%A1%B9%E7%9B%AE%E6%8D%90%E8%B5%A0-blue?style=for-the-badge&logo=telegram&logoColor=pink&color=pink&label=%E8%B5%9E%E5%8A%A9" alt="赞助">
  </a>
</div>
</div>
<div align="center">
  <a href="https://hellogithub.com/repository/607b849c598d48e08fe38789d156ebdc" target="_blank"><img src="https://api.hellogithub.com/v1/widgets/recommend.svg?rid=607b849c598d48e08fe38789d156ebdc&claim_uid=ObuMXUfeHBmk9TI&theme=neutral" alt="Featured｜HelloGitHub" width="160" height="32" /></a>
</div>

[项目下安装以及常用问题文档](https://www.yuque.com/alger-pfg5q/ip4f1a/bmgmfmghnhgwghkm?singleDoc#)

主要功能如下

- 🎵 音乐推荐
- 🔐 账号登录与同步
- 📝 功能
  - 播放历史记录
  - 歌曲收藏管理
  - 歌单 MV 排行榜 每日推荐
  - 自定义快捷键配置（全局或应用内）
- 🎨 界面与交互
  - 沉浸式歌词显示（点击左下角封面进入）
  - 独立桌面歌词窗口
  - 明暗主题切换
  - 迷你模式
  - 状态栏控制
  - 多语言支持
- 🎼 音乐功能
  - 支持歌单、MV、专辑等完整音乐服务
  - 音乐资源解析（基于 @unblockneteasemusic/server）
  - EQ均衡器
  - 定时播放 远程控制播放 倍速播放
  - 高品质音乐
  - 音乐文件下载
  - 搜索 MV 音乐 专辑 歌单 bilibili
  - 音乐单独选择音源解析
- 🚀 技术特性
  - 本地化服务，无需依赖在线API (基于 netease-cloud-music-api)
  - 全平台适配（Desktop & Web & Mobile Web & Android<测试> & ios<后续>）

## 项目简介

一个第三方音乐播放器、本地服务、桌面歌词、音乐下载、最高音质

## 预览地址

[http://music.alger.fun/](http://music.alger.fun/)

## 软件截图

![首页白](./docs/image.png)
![首页黑](./docs/image3.png)
![歌词](./docs/image6.png)
![桌面歌词](./docs/image2.png)
![设置页面](./docs/image4.png)
![音乐远程控制](./docs/image5.png)

## 项目启动

```bash
npm install
npm run dev
```

## 开发文档

点击这里[开发文档](./DEV.md)

## 赞赏☕️

[赞赏列表](http://donate.alger.fun/)
| 微信赞赏 | 支付宝赞赏 |
| :--------------------------------------------------------------------------------: | :--------------------------------------------------------------------------------: |
| <img src="https://github.com/algerkong/algerkong/blob/main/wechat.jpg?raw=true" alt="WeChat QRcode" width=200> <br><small>喝点咖啡继续干</small> | <img src="https://github.com/algerkong/algerkong/blob/main/alipay.jpg?raw=true" alt="Wechat QRcode" width=200> <br><small>来包辣条吧~</small> |

## 项目统计

[![Stargazers over time](https://starchart.cc/algerkong/AlgerMusicPlayer.svg?variant=adaptive)](https://starchart.cc/algerkong/AlgerMusicPlayer)
![Alt](https://repobeats.axiom.co/api/embed/c4d01b3632e241c90cdec9508dfde86a7f54c9f5.svg 'Repobeats analytics image')

## 欢迎提Issues

## 声明

本软件仅用于学习交流，禁止用于商业用途，否则后果自负。
希望大家还是要多多支持官方正版，此软件仅用作开发教学。
