# 云深不知处 · 全版本安装包

自建安卓应用市场「云深不知处」（包名 `com.updater.app`）的历史安装包归档，按 `versionCode` 升序排列，可直接用于回滚或对比测试。

- 应用定位：统一分发 / 一键检测 / 一键更新，支持并行下载与 Shizuku 静默安装
- 签名证书 SHA-256：`77acfa496c3022f74d5f526d32075bb251185c021875cbc1fe34460df94f6723`（同证书，可覆盖安装）
- minSdk 24 / targetSdk 35

## 版本列表

| versionCode | versionName | 大小 (B) | 文件 |
| --- | --- | --- | --- |
| 1 | 1.0.0 | 29147 | [apk/yunshen-1.0.0-vc1.apk](apk/yunshen-1.0.0-vc1.apk) |
| 2 | 1.0.1 | 29147 | [apk/yunshen-1.0.1-vc2.apk](apk/yunshen-1.0.1-vc2.apk) |
| 3 | 1.0.2 | 33243 | [apk/yunshen-1.0.2-vc3.apk](apk/yunshen-1.0.2-vc3.apk) |
| 4 | 1.0.3 | 33243 | [apk/yunshen-1.0.3-vc4.apk](apk/yunshen-1.0.3-vc4.apk) |
| 5 | 1.0.4 | 33243 | [apk/yunshen-1.0.4-vc5.apk](apk/yunshen-1.0.4-vc5.apk) |
| 6 | 1.0.5 | 33243 | [apk/yunshen-1.0.5-vc6.apk](apk/yunshen-1.0.5-vc6.apk) |
| 8 | 1.0.6 | 53723 | [apk/yunshen-1.0.6-vc8.apk](apk/yunshen-1.0.6-vc8.apk) |
| 9 | 1.0.7 | 53723 | [apk/yunshen-1.0.7-vc9.apk](apk/yunshen-1.0.7-vc9.apk) |
| 10 | 1.0.8 | 57819 | [apk/yunshen-1.0.8-vc10.apk](apk/yunshen-1.0.8-vc10.apk) |
| 11 | 1.0.9 | 61915 | [apk/yunshen-1.0.9-vc11.apk](apk/yunshen-1.0.9-vc11.apk) |
| 12 | 1.0.10 | 66011 | [apk/yunshen-1.0.10-vc12.apk](apk/yunshen-1.0.10-vc12.apk) |
| 13 | 1.0.11 | 66011 | [apk/yunshen-1.0.11-vc13.apk](apk/yunshen-1.0.11-vc13.apk) |
| 14 | 1.0.12 | 66011 | [apk/yunshen-1.0.12-vc14.apk](apk/yunshen-1.0.12-vc14.apk) |
| 15 | 1.0.13 | 66011 | [apk/yunshen-1.0.13-vc15.apk](apk/yunshen-1.0.13-vc15.apk) |
| 16 | 1.0.14 | 66011 | [apk/yunshen-1.0.14-vc16.apk](apk/yunshen-1.0.14-vc16.apk) |
| 17 | 1.0.15 | 74203 | [apk/yunshen-1.0.15-vc17.apk](apk/yunshen-1.0.15-vc17.apk) |
| 18 | 1.0.16 | 74203 | [apk/yunshen-1.0.16-vc18.apk](apk/yunshen-1.0.16-vc18.apk) |
| 19 | 1.0.17 | 74203 | [apk/yunshen-1.0.17-vc19.apk](apk/yunshen-1.0.17-vc19.apk) |

> 缺少 versionCode 7：当时版本号直接由 6 跳到 8，属历史跳号，无缺失安装包。

## 主要版本变化

- **1.0.0–1.0.2**：最小可用更新器，单线程下载，深色简洁界面
- **1.0.3–1.0.5**：清单多源探测、图标与详情页
- **1.0.6–1.0.8**：浅色 vivo 商店风改版；此区间存在底部导航挤压、Shizuku AIDL 缺类问题
- **1.0.9**：底部导航 4 tab（首页/更新/已装/我的）+「我的」页统计；补齐 aidl/shared 依赖，修复开启 Shizuku 后闪退
- **1.0.10**：Shizuku 静默安装真正可用（先 cp 到 /data/local/tmp 再 pm install，绕开 /Android/data 读取限制）；新增「允许安装未知应用」引导；安装取消不再卡在「安装中」
- **1.0.11**：HapRunner 详情页新增「内置应用：黑马云音乐」区块（包名、版本号、约 86 MB、导入方式）
- **1.0.12**：断点续传与失败重试、清单本地缓存、装完清缓存包、列表可直接「打开」、详情页 SHA-256 与下载源
- **1.0.15**：详情页改成应用市场样式（图标/副标题、五项指标、详情-评论-推荐三栏、截图与标签、底部操作栏）
- **1.0.16**：指标改真实口径（暂无评分/内测/未分级），状态显示本机版本
- **1.0.17**：截图区加标题并修正比例；清单图片地址带时间戳，换图立即生效
- **1.0.14**：多任务排队——同时点多个更新不再被拒，后点的自动入队并立即开始下载；商场新增接入指南
- **1.0.13**：下载/安装流水线化，并发 4，下完即装，不再等最慢的包

## Releases

每个版本都有独立Release，资产即对应安装包：<https://github.com/180lisilence/yunshen-ota/releases>
## 下载方式

单包直链（以最新版为例）：

```
https://github.com/180lisilence/yunshen-ota/raw/main/apk/yunshen-1.0.17-vc19.apk
```

服务器分发（应用内清单源）：

```
http://206.187.214.190:8000/updater/manifest.json
```

## 说明

- 安装包均为当时构建产物原样归档，未重新签名。
- `versions.json` 为机器可读的版本索引（版本号、versionCode、文件大小、文件名）。
| 20 | 1.0.18 | 74203 | [apk/yunshen-1.0.18-vc20.apk](apk/yunshen-1.0.18-vc20.apk) |
| 21 | 1.0.19 | 74203 | [apk/yunshen-1.0.19-vc21.apk](apk/yunshen-1.0.19-vc21.apk) |
| 22 | 1.0.20 | 74203 | [apk/yunshen-1.0.20-vc22.apk](apk/yunshen-1.0.20-vc22.apk) |
| 23 | 1.0.21 | 74203 | [apk/yunshen-1.0.21-vc23.apk](apk/yunshen-1.0.21-vc23.apk) |
| 24 | 1.0.22 | 74203 | [apk/yunshen-1.0.22-vc24.apk](apk/yunshen-1.0.22-vc24.apk) |
| 25 | 1.0.23 | 74203 | [apk/yunshen-1.0.23-vc25.apk](apk/yunshen-1.0.23-vc25.apk) |
| 26 | 1.0.24 | 74203 | [apk/yunshen-1.0.24-vc26.apk](apk/yunshen-1.0.24-vc26.apk) |
| 27 | 1.0.25 | 74203 | [apk/yunshen-1.0.25-vc27.apk](apk/yunshen-1.0.25-vc27.apk) |
| 28 | 1.0.26 | 94683 | [apk/yunshen-1.0.26-vc28.apk](apk/yunshen-1.0.26-vc28.apk) |
| 29 | 1.0.27 | 94683 | [apk/yunshen-1.0.27-vc29.apk](apk/yunshen-1.0.27-vc29.apk) |
| 30 | 1.0.28 | 94683 | [apk/yunshen-1.0.28-vc30.apk](apk/yunshen-1.0.28-vc30.apk) |
| 31 | 1.0.29 | 98779 | [apk/yunshen-1.0.29-vc31.apk](apk/yunshen-1.0.29-vc31.apk) |
| 32 | 1.0.30 | 102875 | [apk/yunshen-1.0.30-vc32.apk](apk/yunshen-1.0.30-vc32.apk) |
| 33 | 1.0.31 | 106971 | [apk/yunshen-1.0.31-vc33.apk](apk/yunshen-1.0.31-vc33.apk) |
| 34 | 1.0.32 | 106971 | [apk/yunshen-1.0.32-vc34.apk](apk/yunshen-1.0.32-vc34.apk) |
| 35 | 1.0.33 | 106971 | [apk/yunshen-1.0.33-vc35.apk](apk/yunshen-1.0.33-vc35.apk) |
| 36 | 1.0.34 | 106971 | [apk/yunshen-1.0.34-vc36.apk](apk/yunshen-1.0.34-vc36.apk) |
| 37 | 1.0.35 | 111067 | [apk/yunshen-1.0.35-vc37.apk](apk/yunshen-1.0.35-vc37.apk) |
| 38 | 1.0.36 | 111067 | [apk/yunshen-1.0.36-vc38.apk](apk/yunshen-1.0.36-vc38.apk) |
| 39 | 1.0.37 | 115163 | [apk/yunshen-1.0.37-vc39.apk](apk/yunshen-1.0.37-vc39.apk) |
| 40 | 1.0.38 | 119259 | [apk/yunshen-1.0.38-vc40.apk](apk/yunshen-1.0.38-vc40.apk) |
| 41 | 1.0.39 | 119259 | [apk/yunshen-1.0.39-vc41.apk](apk/yunshen-1.0.39-vc41.apk) |
| 42 | 1.0.40 | 119259 | [apk/yunshen-1.0.40-vc42.apk](apk/yunshen-1.0.40-vc42.apk) |
| 43 | 1.0.41 | 123355 | [apk/yunshen-1.0.41-vc43.apk](apk/yunshen-1.0.41-vc43.apk) |
| 44 | 1.0.42 | 123355 | [apk/yunshen-1.0.42-vc44.apk](apk/yunshen-1.0.42-vc44.apk) |
| 45 | 1.0.43 | 127451 | [apk/yunshen-1.0.43-vc45.apk](apk/yunshen-1.0.43-vc45.apk) |
| 46 | 1.0.44 | 131547 | [apk/yunshen-1.0.44-vc46.apk](apk/yunshen-1.0.44-vc46.apk) |
| 48 | 1.0.46 | 131547 | [apk/yunshen-1.0.46-vc48.apk](apk/yunshen-1.0.46-vc48.apk) |
| 49 | 1.0.47 | 131547 | [apk/yunshen-1.0.47-vc49.apk](apk/yunshen-1.0.47-vc49.apk) |
| 50 | 1.0.48 | 131547 | [apk/yunshen-1.0.48-vc50.apk](apk/yunshen-1.0.48-vc50.apk) |
| 51 | 1.0.49 | 135643 | [apk/yunshen-1.0.49-vc51.apk](apk/yunshen-1.0.49-vc51.apk) |
| 52 | 2.0.0 | 135643 | [apk/yunshen-2.0.0-vc52.apk](apk/yunshen-2.0.0-vc52.apk) |
| 53 | 2.0.1 | 135643 | [apk/yunshen-2.0.1-vc53.apk](apk/yunshen-2.0.1-vc53.apk) |
| 54 | 2.0.2 | 135643 | [apk/yunshen-2.0.2-vc54.apk](apk/yunshen-2.0.2-vc54.apk) |
| 55 | 2.0.3 | 143835 | [apk/yunshen-2.0.3-vc55.apk](apk/yunshen-2.0.3-vc55.apk) |
| 56 | 2.1.0 | 143835 | [apk/yunshen-2.1.0-vc56.apk](apk/yunshen-2.1.0-vc56.apk) |
| 57 | 2.1.1 | 143835 | [apk/yunshen-2.1.1-vc57.apk](apk/yunshen-2.1.1-vc57.apk) |
| 58 | 2.2.0 | 147931 | [apk/yunshen-2.2.0-vc58.apk](apk/yunshen-2.2.0-vc58.apk) |
| 59 | 2.2.1 | 143835 | [apk/yunshen-2.2.1-vc59.apk](apk/yunshen-2.2.1-vc59.apk) |
| 60 | 2.2.2 | 143835 | [apk/yunshen-2.2.2-vc60.apk](apk/yunshen-2.2.2-vc60.apk) |
| 61 | 2.2.3 | 143835 | [apk/yunshen-2.2.3-vc61.apk](apk/yunshen-2.2.3-vc61.apk) |
| 62 | 2.2.4 | 147931 | [apk/yunshen-2.2.4-vc62.apk](apk/yunshen-2.2.4-vc62.apk) |
| 63 | 2.2.5 | 143835 | [apk/yunshen-2.2.5-vc63.apk](apk/yunshen-2.2.5-vc63.apk) |
| 64 | 2.2.6 | 143835 | [apk/yunshen-2.2.6-vc64.apk](apk/yunshen-2.2.6-vc64.apk) |
| 66 | 2.2.8 | 143835 | [apk/yunshen-2.2.8-vc66.apk](apk/yunshen-2.2.8-vc66.apk) |
| 67 | 2.2.9 | 143835 | [apk/yunshen-2.2.9-vc67.apk](apk/yunshen-2.2.9-vc67.apk) |
| 68 | 2.2.10 | 143835 | [apk/yunshen-2.2.10-vc68.apk](apk/yunshen-2.2.10-vc68.apk) |
| 69 | 2.2.11 | 143835 | [apk/yunshen-2.2.11-vc69.apk](apk/yunshen-2.2.11-vc69.apk) |
| 70 | 2.2.12 | 152027 | [apk/yunshen-2.2.12-vc70.apk](apk/yunshen-2.2.12-vc70.apk) |
| 71 | 2.2.13 | 152027 | [apk/yunshen-2.2.13-vc71.apk](apk/yunshen-2.2.13-vc71.apk) |
| 72 | 2.2.14 | 152027 | [apk/yunshen-2.2.14-vc72.apk](apk/yunshen-2.2.14-vc72.apk) |
| 73 | 2.2.15 | 143835 | [apk/yunshen-2.2.15-vc73.apk](apk/yunshen-2.2.15-vc73.apk) |
| 74 | 2.2.16 | 143835 | [apk/yunshen-2.2.16-vc74.apk](apk/yunshen-2.2.16-vc74.apk) |
| 75 | 2.2.17 | 147931 | [apk/yunshen-2.2.17-vc75.apk](apk/yunshen-2.2.17-vc75.apk) |
| 76 | 2.2.18 | 147931 | [apk/yunshen-2.2.18-vc76.apk](apk/yunshen-2.2.18-vc76.apk) |
| 77 | 2.2.19 | 147931 | [apk/yunshen-2.2.19-vc77.apk](apk/yunshen-2.2.19-vc77.apk) |
| 78 | 2.2.20 | 147931 | [apk/yunshen-2.2.20-vc78.apk](apk/yunshen-2.2.20-vc78.apk) |
| 79 | 2.2.21 | 147931 | [apk/yunshen-2.2.21-vc79.apk](apk/yunshen-2.2.21-vc79.apk) |
| 80 | 2.2.22 | 147931 | [apk/yunshen-2.2.22-vc80.apk](apk/yunshen-2.2.22-vc80.apk) |
| 82 | 2.2.24 | 160219 | [apk/yunshen-2.2.24-vc82.apk](apk/yunshen-2.2.24-vc82.apk) |
| 83 | 2.2.25 | 160219 | [apk/yunshen-2.2.25-vc83.apk](apk/yunshen-2.2.25-vc83.apk) |
| 84 | 2.2.26 | 160219 | [apk/yunshen-2.2.26-vc84.apk](apk/yunshen-2.2.26-vc84.apk) |
| 85 | 2.2.27 | 164315 | [apk/yunshen-2.2.27-vc85.apk](apk/yunshen-2.2.27-vc85.apk) |
| 86 | 2.2.28 | 164315 | [apk/yunshen-2.2.28-vc86.apk](apk/yunshen-2.2.28-vc86.apk) |
| 87 | 2.2.29 | 168411 | [apk/yunshen-2.2.29-vc87.apk](apk/yunshen-2.2.29-vc87.apk) |
| 88 | 2.2.30 | 168411 | [apk/yunshen-2.2.30-vc88.apk](apk/yunshen-2.2.30-vc88.apk) |
| 89 | 2.2.31 | 160219 | [apk/yunshen-2.2.31-vc89.apk](apk/yunshen-2.2.31-vc89.apk) |
| 90 | 2.2.32 | 168411 | [apk/yunshen-2.2.32-vc90.apk](apk/yunshen-2.2.32-vc90.apk) |
| 91 | 2.2.33 | 168411 | [apk/yunshen-2.2.33-vc91.apk](apk/yunshen-2.2.33-vc91.apk) |
| 92 | 2.2.34 | 172507 | [apk/yunshen-2.2.34-vc92.apk](apk/yunshen-2.2.34-vc92.apk) |
| 93 | 2.2.35 | 176603 | [apk/yunshen-2.2.35-vc93.apk](apk/yunshen-2.2.35-vc93.apk) |
| 94 | 2.2.36 | 176603 | [apk/yunshen-2.2.36-vc94.apk](apk/yunshen-2.2.36-vc94.apk) |
| 95 | 2.2.37 | 176603 | [apk/yunshen-2.2.37-vc95.apk](apk/yunshen-2.2.37-vc95.apk) |
| 96 | 2.2.38 | 176603 | [apk/yunshen-2.2.38-vc96.apk](apk/yunshen-2.2.38-vc96.apk) |
| 97 | 2.2.39 | 176603 | [apk/yunshen-2.2.39-vc97.apk](apk/yunshen-2.2.39-vc97.apk) |
| 98 | 2.2.40 | 172507 | [apk/yunshen-2.2.40-vc98.apk](apk/yunshen-2.2.40-vc98.apk) |
| 99 | 2.2.41 | 180699 | [apk/yunshen-2.2.41-vc99.apk](apk/yunshen-2.2.41-vc99.apk) |
| 100 | 2.2.42 | 180699 | [apk/yunshen-2.2.42-vc100.apk](apk/yunshen-2.2.42-vc100.apk) |
| 101 | 2.2.43 | 172507 | [apk/yunshen-2.2.43-vc101.apk](apk/yunshen-2.2.43-vc101.apk) |
| 102 | 2.2.44 | 172507 | [apk/yunshen-2.2.44-vc102.apk](apk/yunshen-2.2.44-vc102.apk) |
| 103 | 2.2.45 | 172507 | [apk/yunshen-2.2.45-vc103.apk](apk/yunshen-2.2.45-vc103.apk) |
| 104 | 2.2.46 | 172507 | [apk/yunshen-2.2.46-vc104.apk](apk/yunshen-2.2.46-vc104.apk) |
| 105 | 2.2.47 | 176603 | [apk/yunshen-2.2.47-vc105.apk](apk/yunshen-2.2.47-vc105.apk) |
| 106 | 2.2.48 | 180699 | [apk/yunshen-2.2.48-vc106.apk](apk/yunshen-2.2.48-vc106.apk) |
| 107 | 2.2.49 | 180699 | [apk/yunshen-2.2.49-vc107.apk](apk/yunshen-2.2.49-vc107.apk) |
| 108 | 2.2.50 | 180699 | [apk/yunshen-2.2.50-vc108.apk](apk/yunshen-2.2.50-vc108.apk) |
| 109 | 2.2.51 | 184795 | [apk/yunshen-2.2.51-vc109.apk](apk/yunshen-2.2.51-vc109.apk) |
| 110 | 2.2.52 | 184795 | [apk/yunshen-2.2.52-vc110.apk](apk/yunshen-2.2.52-vc110.apk) |
| 111 | 2.2.53 | 184795 | [apk/yunshen-2.2.53-vc111.apk](apk/yunshen-2.2.53-vc111.apk) |
| 112 | 2.2.54 | 184795 | [apk/yunshen-2.2.54-vc112.apk](apk/yunshen-2.2.54-vc112.apk) |
| 113 | 2.2.55 | 184795 | [apk/yunshen-2.2.55-vc113.apk](apk/yunshen-2.2.55-vc113.apk) |
| 114 | 2.2.56 | 184795 | [apk/yunshen-2.2.56-vc114.apk](apk/yunshen-2.2.56-vc114.apk) |
| 115 | 2.2.57 | 201179 | [apk/yunshen-2.2.57-vc115.apk](apk/yunshen-2.2.57-vc115.apk) |
| 116 | 2.2.58 | 201179 | [apk/yunshen-2.2.58-vc116.apk](apk/yunshen-2.2.58-vc116.apk) |
