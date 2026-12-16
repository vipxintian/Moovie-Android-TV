# MoovieBox
根据网站https://moovie.c2v2.com
进行二次创造，重新为电视设计UI和操作逻辑

# 影牛TV · Android TV 版使用说明

一个给电视用的「观影管理 + 自带片源播放器」App，按 Moovie 影牛（mooviebox.c2v2.com）公开文案描述的八件事做成电视版：

看电影/剧集信息 → 标记想看/看过 → 追更新 → 片单 → 短评打分 → 统计与月度报告 → 用自己填的播放源播放 → 进度续播并记录。

App 本身**不带任何影视内容**，只管理信息 + 播放你自己配的源，和你访问那个网站做的事情是一样的。

---

## 1. 安装

| 项目 | 值 |
| --- | --- |
| 安装包 | `影牛TV-1.0.apk`（10.1 MB，APK Signature Scheme v2 签名，Android 7+ 通用） |
| 包名 | `com.vipxintian.moovie` |
| 最低系统 | Android 9（API 28），目标 API 28 |
| 支持形态 | 电视（Leanback 启动器图标 + 320×180 banner）/ 手机平板横屏也能用 |

三种装法，挑一种：

1. **U 盘**：把 APK 拷到 U 盘 → 插电视 → 用电视自带的「文件管理/U 盘安装」打开即可。
2. **局域网推送**：电视和电脑在同一 WiFi，电视开启「ADB 调试」，电脑执行
   `adb connect 电视IP:5555` → `adb install -r 影牛TV-1.0.apk`
3. **当贝/沙发等市场**的「本地安装」入口。

> 首次启动如果系统提示「未知来源」，允许一次即可。安装后图标名是「影牛TV」。

---

## 2. 遥控器怎么用（重点）

整个 App 是按「只有方向键 + OK + 返回」设计的，触摸屏不是必需。

### 主界面（首页/发现/搜索/片单/想看/看过/统计/设置）

| 按键 | 作用 |
| --- | --- |
| 上 / 下 | 左侧导航栏内上下移动；在内容区时在行与行之间移动 |
| 左 | 行内向左；**已经在最左边时按左会跳回左侧导航栏** |
| 右 | 行内向右；在导航栏时按右回到内容区 |
| OK | 进入详情 / 打开卡片 / 触发按钮 |
| 长按 OK | 在任意海报卡上直接「标记看过」（再长按取消） |
| 返回 | 先回到首页，再按一次退出 App |
| 菜单键 / 搜索键 | 任意页面直接跳到搜索 |

焦点表现：导航项聚焦放大 + 橙色竖条 + 底色；卡片聚焦放大 1.075 + 橙色描边环 + 投影；横向行会自动把聚焦卡**滚到屏幕中间**，不用手动拖。

### 详情页

- 上/下 在「播放按钮 → 想看/看过/打分/加入片单/写短评 → 选集 → 相似推荐」之间移动
- 剧集的「选集」是一格一格的按钮，左右移动选第几集，OK 直接播这一集
- 打分、写短评、新建片单会弹出电视友好的输入弹层（调系统输入法，也可以用遥控器方向键逐字选）

### 播放器

| 按键 | 控制条隐藏时 | 控制条显示时 |
| --- | --- | --- |
| OK | 播放 / 暂停 | 点当前按钮 |
| ← / → | 快退 / 快进 10 秒（屏幕中间会提示「快进 10 秒 · 12:34」） | 在底部按钮之间移动 |
| ↑ | 呼出控制条 | — |
| ↓ | 收控制条 | 收控制条 |
| 菜单键 | 打开「选集」面板 | 同左 |
| 下一曲/上一曲键 | 下一集 / 上一集 | 同左 |
| 返回 | 收起控制条 | 退出播放，进度已存 |

底部按钮：`选集`（仅剧集）/`倍速`/`画面`（适应、裁剪、拉伸）/`音轨`/`字幕`（可关）。
播放失败会弹面板，给「重试 / 换一个源 / 返回」三个选择。
进度每 5 秒、切后台、退出各存一次；下次进来从上次位置续播并提示。

### 网页模式（给 iframe 型片源兜底）

有些片源必须在网页里播。App 内置了一个 WebView 播放器，并且把遥控器事件翻译成网页操作：

- 方向键 = 按几何距离找相邻可点元素并移焦点（当前元素有橙色描边）
- OK = 点击
- 返回 = 先退出网页全屏视频，再网页后退，最后退出
- 全屏视频由 App 接管渲染，遥控器按键照旧能用

---

## 3. 配播放源（自己填，App 不提供）

`设置 → 播放源管理 → 新建`。一个源 = 一个 URL 模板，App 把占位符替换成当前片子的信息：

| 占位符 | 含义 | 例子 |
| --- | --- | --- |
| `{id}` | 内部 ID | `tmdb:1000` |
| `{tmdb}` | TMDB 数字 ID | `1000` |
| `{title}` | 片名（URL 编码） | `%E4%B8%89%E4%BD%93` |
| `{year}` | 年份 | `2023` |
| `{season}` / `{episode}` | 季 / 集 | `1` / `5` |
| `{s2}` / `{e2}` | 补零的季集 | `01` / `05` |
| `{type}` | `movie` 或 `tv` | `tv` |

源类型：

- `direct` —— 直链，用内置 ExoPlayer 播放，支持 mp4 / m3u8(HLS) / mpd / flv 等
- `web` —— 网页，交给 WebView 播放器

示例模板：

```
https://你的源.example/api/play?tmdb={tmdb}&s={season}&e={episode}&type={type}
https://你的源.example/vod/{type}/{tmdb}/index.m3u8
https://你的站.example/player?title={title}&season={season}&episode={episode}
```

请求头按「每行一个」写，例如：

```
Referer: https://你的站.example/
User-Agent: Mozilla/5.0
```

`http://` 源也能播（App 已放开明文流量），但部分电视系统对 http 有额外限制，能用 https 尽量用 https。

> 上线时 App 里预置了一条**演示片源**（公开示例视频 Big Buck Bunny），只是为了让「播放」按钮在没配源时也有反应。它指向国外服务器，国内网络大概打不开，请直接删掉或改成你自己的源。

---

## 4. 数据从哪来

- **内置 28 部真实影片/剧集**（16 电影 + 12 剧集，含导演、主演、简介、评分、季集数），首次启动就写进本地库，所以断网也能看、能标记。
- **可选在线数据**：`设置 → 数据源 → TMDB API Key` 填上 TMDB 的 v3 key 或 v4 Token（长度 > 60 且带 `.` 会当作 v4 Token 走 Bearer），之后「发现」「搜索」会在线拉 TMDB 数据与真实海报。
- **所有标记、评分、短评、进度、片单、播放源都只存在这台电视上**（`/data/data/com.moovie.tv/files/store.json`），不上传。设置里可以「导出 JSON」备份。

---

## 5. 页面一览

| 页面 | 内容 |
| --- | --- |
| 首页 | 大图 Hero（今天更新/继续观看） + 继续观看 + 今天更新 + 热门电影 + 热门剧集 + 高分口碑 + 为你推荐 |
| 发现 | 全部/电影/剧集 × 热度/评分/最新，六列海报网格 |
| 搜索 | 热词一键搜 + 系统输入法输入；没输入时直接给高分推荐 |
| 片单 | 自建合辑，一行一个片单；空片单里有「去发现里挑片子」，长按卡片移出 |
| 想看 / 看过 | 自己的两个清单，长按取消标记 |
| 统计 | 看过/想看/累计时长/片单数 + 今年每月柱状图 + 口味分布 + 打开月度报告 |
| 月度报告 | 本月看过几部、累计小时、平均分、这个月看完的海报墙、口味偏向一句话 |
| 设置 | TMDB Key/接口地址/图片地址、自动连播、记忆续播、网页源优先、默认倍速、播放源管理、站点地址、导出数据、遥控器说明、关于 |

---

## 6. 想自己改代码

源码在 `MoovieTV/`，纯 Java + 纯代码搭 UI（没有 XML 布局、没有 AppCompat/RecyclerView/Leanback），只依赖 `androidx.media3`。

```
MoovieTV/
├── app/src/main/java/com/moovie/tv/
│   ├── App.java
│   ├── data/      Media / UserState / PlaySource / Resolver / Settings / Store / Tmdb
│   ├── net/       Http.java
│   └── ui/        D(尺寸与配色) / U(工具) / Img(海报缓存) / CardView / WideCardView / TvRow / Grid /
│                  SmartScroll / Btn / Sheet / SeekBarView / Page /
│                  MainActivity / HomePage / DiscoverPage / SearchPage / CollectionsPage /
│                  LibraryPage / StatsPage / SettingsPage / DetailActivity / PlayerActivity /
│                  WebPlayerActivity / ReportActivity / Actions
├── app/src/main/assets/   library.json（种子数据）+ posters + backdrops
└── app/src/test/java/com/moovie/tv/   Robolectric 冒烟测试
```

尺寸系统的关键：所有字号/间距都按「1920 宽下的设计像素」写，运行时 `D.px(n) = n × 实际屏宽 / 1920` 等比缩放，1080p 是 1.0，4K 是 2.0，所以界面在不同电视上比例一致。

重新编译（JDK 17 + Android SDK 33）：

```bash
export JAVA_HOME=/path/to/jdk17
export ANDROID_SDK_ROOT=/path/to/android-sdk
cd MoovieTV
./gradlew assembleRelease      # 产物 app/build/outputs/apk/release/
```

签名用的是工程里自带的 `keystore/moovietv.jks`（口令都是 `moovietv`），自己发布请换掉。

### 自带测试

`./gradlew testDebugUnitTest` 会在 Android 9（API 28）环境下用 Robolectric 真跑一遍：

- 主界面 8 个页面逐个构建 + 布局 + 焦点刷新
- 28 部片子的详情页逐个打开
- 遥控器「左出内容区、右回内容区」的焦点流转
- 月度报告（有数据/无数据）、弹层（选项/评分/输入/确认）、网页播放器、播放器 Activity
- 数据落盘与导出

当前全部通过（10 项）。

---

## 7. 关于原网站，需要说清楚的一点

调研阶段我在这台机器上访问 `https://mooviebox.c2v2.com/` 一直返回 503（`upstream connect error`），浏览器、curl 都拿不到页面，只有首页缓存能读到一句标题「Moovie 影牛 - 发现你的下一部电影」。

所以**没法逐行读它的前端代码**，这个 App 是按站点公开文案里列出的八项功能做的等价实现，不是扒站搬运：

1. 观影管理 + 自带播放器
2. 想看 / 看过 / 片单
3. 追更新（首页「今天更新」）
4. 热门榜单 / 相似推荐 / 个性化推荐（口味分布）
5. 通用播放器 + 用户自填播放源 + 进度多端（本机）同步
6. 播放源只存本地
7. 短评 / 月度报告
8. 资料来自豆瓣与 TMDB（这里用 TMDB，可填 Key）

如果你能提供该站登录后的页面截图、接口返回或前端 bundle，我可以按真实字段把页面和数据结构对齐。

## 8. 已知限制

- 只在 Android 9 的 Robolectric 环境里验证过构建、布局、焦点流转与各页面启动；**没有在真实电视或模拟器上跑过实机播放**（当前机器 2 核 3G、无 KVM，跑不动模拟器），首次装到电视上如果遇到个别机型差异，把现象告诉我我改。
- 内置演示片源指向国外示例视频，国内多半打不开；正式使用请配自己的源。
- 在线数据、海报需要能访问 api.themoviedb.org / image.tmdb.org；访问不了时自动退回本地 28 部内置数据与本地海报。
- 播放能力取决于片源本身（编码、防盗链、DRM）；DRM 加密的源 ExoPlayer 播不了，请改用 `web` 类型源。
