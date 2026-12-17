# 影牛TV · Android TV 版使用说明（v1.5）

给电视 / 投影仪用的「在线找片 + 自动找源播放器」：按 Moovie 影牛（https://mooviebox.c2v2.com/ ）站点公开协议做的 Android 9 电视客户端。

v1.5 是一次**大刀阔斧式精简 + 在线能力增强**版本，核心变化一句话：**导航只留 4 个栏目，删掉发现 / 海报墙独立页 / 片单 / 想看 / 统计 / 月度报告，把搜索升级为「影牛在线片库 + 40 个在线片源 + 本地片库」三路并发在线搜索，首页保留一块 6 列真实海报图片墙。**

| 项目 | 值 |
| --- | --- |
| 安装包 | `影牛TV-1.5.apk` |
| 包名 | `com.vipxintian.moovie`（同签名，可直接覆盖安装 v1.1 ~ v1.4） |
| 版本 | versionName `1.5` · versionCode `6` |
| 最低系统 | Android 9（API 28），targetSdk 28 |
| 支持形态 | Android TV / 投影仪 / 电视盒子；手机平板横屏也能用 |
| 权限 | `INTERNET`、`ACCESS_NETWORK_STATE` |
| 签名 | `keystore/moovietv.jks`（SHA-256：`0640aa8b…f653ad`，与旧版一致） |

> 界面截图共 14 张，放在同目录 `截图/` 下（1920×1080）：`home.png`（首页 Hero）、`home_wall.png` / `home_wall2.png`（6 列真实海报墙）、`home_rows.png`（热门剧集 / 综艺行）、`search.png`（搜索空态热词 + 精选高分）、`search_results.png`（三区搜索结果：在线片库 / 在线片源）、`search_sources.png`（在线片源 / 本地片库）、`focus.png`（海报卡焦点态）、`watched.png`（看过）、`settings.png` / `settings_more.png`（设置）、`detail0.png` / `detail1.png`（电影 / 剧集详情）、`player.png`（播放器）。

---

## 1. v1.5 改了什么（对照 v1.4）

### 1.1 导航栏精简为 4 个栏目

顶部 Dock 现在只有：**首页 · 搜索 · 看过 · 设置**（栏目标签字号 31、带线条图标、白色玻璃聚焦胶囊 + 当前栏目暖橙淡底，沿用 MarcoMovie 风格）。

从**底层代码**删除的类目与文件（不是隐藏入口，而是数据结构、页面、清单声明、同步逻辑全部移除）：

| 已删除 | 说明 |
| --- | --- |
| 发现页 `DiscoverPage.java` | 整页删除，首页热门行代替 |
| 海报墙独立页 `WallPage.java` | 整页删除；首页保留「海报墙」区块（真实海报图片，见 §3） |
| 片单 `CollectionsPage.java` | 整页删除；`Store.Collection`、`createCollection`、`addToCollection` 全部删除 |
| 想看 `LibraryPage.java` | 整页删除；`UserState.want`、`Store.setWant/wantList` 删除 |
| 统计 `StatsPage.java` | 整页删除 |
| 月度报告 `ReportActivity.java` | 整页删除（AndroidManifest 声明也已删）；`AccountData.Report / WallItem / Coll`、`AccountSync.parseMonthly` 删除 |
| 账号同步里的想看 / 片单 / 月报 / 海报墙 | 同步只保留：播放源、账号档案、**看过片库（只取 status=watched）**、观看进度、海报补全 |

### 1.2 搜索升级：三路并发在线搜索

见 §4；首页 Hero / 海报墙 / 热门行全部优先来自影牛站点在线片库，真实海报图片。

### 1.3 首页海报墙显示真实海报图片

见 §3；同时把内置 28 部影片的 `assets/posters/00.jpg~27.jpg`（420×588/630）和 `assets/backdrops/00.jpg~27.jpg`（1280×720）全部换成了**真实豆瓣海报 / 剧照**，断网也不会再看到占位色块。

### 1.4 版本

包名保持 `com.vipxintian.moovie`，versionName `1.5`，versionCode `6`。

---

## 2. 安装与首次启动

三种装法：

1. **U 盘**：把 `影牛TV-1.5.apk` 拷到 U 盘 → 插电视 → 用电视「文件管理 / U 盘安装」打开。
2. **局域网 ADB**：电视开「ADB 调试」，电脑执行：
   `adb connect 电视IP:5555`
   `adb install -r 影牛TV-1.5.apk`
3. 当贝 / 沙发等市场的「本地安装」入口。

首次启动会看到「未知来源」提示时允许一次；图标名「影牛TV」。首次联网打开首页会自动拉取影牛在线榜单（约 2~5 秒），不需要登录、也不需要 TMDB Key。

---

## 3. 首页（Hero + 继续观看 + 海报墙 + 热门行）

从上到下：

| 区块 | 内容 | 数据来源 |
| --- | --- | --- |
| 满幅 Hero（660 高） | 背景剧照 + 「★ 影牛在线 · 本周热门」小标 + 片名（74px）+ 评分 / 年份 / 类型 / 地区 + 3 行简介 + `▶ 立即播放` / `查看详情` | 在线片库 `movie` 榜首；离线时用本地 28 部里的「今日更新 → 继续观看 → 最高分」 |
| 继续观看 | 宽卡 680×238：海报 + 片名 + 「上次看到 1:00:00 · 还剩 70 分钟」进度条；OK 从上次进度续播 | 本机观看进度 |
| **海报墙**（6 列大卡） | 6 列 × 3 行，共 18 张 **258×386 真实海报卡**，每张有评分星标、片名、类型·年份；方向键移动、OK 进详情、长按 OK 标记看过 | 在线时：`movie / tv / show` 三榜交替取 18 部（电影 6 + 剧集 6 + 综艺 6）；离线时：内置 28 部真实豆瓣海报 |
| 热门电影 | 横向大卡行（最多 14 部） | 影牛在线片库 `movie` 榜（24 部） |
| 热门剧集 | 横向大卡行（最多 14 部） | 影牛在线片库 `tv` 榜（24 部） |
| 热门综艺 | 横向大卡行（最多 14 部） | 影牛在线片库 `show` 榜（24 部） |
| 高分口碑 | 横向大卡行（12 部） | 本地片库评分最高（含种子库真实海报） |

- 在线榜单接口：`GET /api/htmx/row/chart/{movie|tv|show}`（带 `HX-Request: true` 与 `Referer`，无需登录），实测每榜 24 部。
- 榜单卡片里的 `data-img` 是影牛签名的真实海报地址（`/img/...?sig=…&size=thumb`，约 420×588），直接由卡片的 `Img` 加载（内存 + 磁盘缓存，带 UA）。
- 在线条目会和本地种子库 / 账号条目**自动合并去重**：先按 `siteId`，再按「片名（去季名）+ 年份差 ≤1」关联到同一条目，所以首页不会出现两张《让子弹飞》。在线独有片才新建 `site:<站点ID>` 条目。
- 首次启动如果断网：首页自动用 28 部内置真实海报兜底；联网后回到首页（或 60 秒后重新进首页）会自动再拉在线榜单，不需要重启 App。
- 首页 Hero 只对「在线独有」条目再请求一次 `/m/<id>` 详情页取 16:9 剧照与简介；种子条目直接用自己的真实背景剧照，不重复请求、不覆盖打包海报。

---

## 4. 搜索（在线内容三路并发）

入口：顶部 Dock「搜索」，或遥控器「菜单键 / 搜索键」随时进入。

### 4.1 怎么搜

1. **输入关键词**：焦点落在「输入关键词」按钮 → OK 弹出输入框（支持遥控器软键盘 / 电视输入法）→ 确定。例如：`狂飙`、`三体`、`繁花`、`让子弹飞`。
2. **热词一键搜**：下方 8 个热词胶囊：`狂飙 / 庆余年 / 三体 / 繁花 / 流浪地球 / 奥本海默 / 宫崎骏 / 悬疑`，点一下直接搜。
3. 想再搜一次同一个词、或网络不好时重试：点旁边的「搜索」按钮；「清空」回到初始态（热词 + 精选高分 18 张真实海报）。

### 4.2 结果分三区（互不阻塞，哪个先回来先显示）

| 分区 | 来源 | 返回速度 | 每张卡能做什么 |
| --- | --- | --- | --- |
| **在线片库** | 影牛站点 `GET /api/htmx/search?q=关键词`，不需要登录 | 约 1~3 秒 | 真实海报、年份、类型、豆瓣评分；OK 进详情页（自动从 `/m/<id>` 补全背景剧照 / 简介 / 导演 / 主演 / 正片海报）→ 点播放用 40 源找源 |
| **在线片源** | 内置 40 个公开苹果 CMS 源（+ 你的订阅源）并发搜索：12 线程、单源 4 秒、总时限约 9 秒，按片名匹配打分去重，最多 24 部 | 约 5~10 秒 | 卡片带海报与「在线片源 · 某源 · 备注 · N 条线路」；OK 进详情（剧集自动列出选集）→ 点播放**立刻列出预置线路**，不用再等 10~16 秒找源；选一条线路直接开播 |
| **本地片库** | 本机 Store：内置 28 部 + 看过 + 之前在线搜索加入的条目（按片名 / 演员 / 导演 / 类型匹配） | 立即 | 点进详情 / 播放 |

- 搜索中会显示明确提示：「正在搜索「关键词」…」「正在并发搜索 40 个在线片源…（约 5～10 秒）」。
- 某个分区没结果会给出原因与建议（如「在线片源暂未找到，可能是名字略有差异，试试更短的片名，或检查网络 / 设置里的订阅播源」）。
- 结果页是**整页滚动**（标题、搜索栏、热词、三个分区一起滚），不会再出现海报盖住搜索栏；方向键在网格内移动，到顶部按「上」回到搜索栏与热词。
- 输入新关键词会作废旧请求（序号校验），旧结果不会串到新结果里。
- 点在线片源结果后：`OnlineSearch.toMedia` 会把源站线路（`vod_play_from / vod_play_url` 解析出的每条线路与剧集）预置进 `SourceHub` 缓存并入本地库；详情页可以选集，播放时直接走「在线片源直达」线路面板（`★ 线路名（在线片源直达）`）。
- 在线片库详情页的剧集：`/m/<id>` 的 `kicker`（如「剧集 · 全 39 集」）会把默认 `movie` 纠正为 `tv`；站点详情不提供播放流，点播放时由 40 源按片名找线路，播放器内可切集 / 换源。

---

## 5. 看过

入口：顶部 Dock「看过」。

- 显示所有标记为看过的片子（6 列大卡，带真实海报）；右上角显示数量胶囊。
- 卡片 **OK** 进详情；**长按 OK** 取消看过（会同步写回账号）。
- 空状态有「去搜索在线内容」按钮，直接跳到搜索页。
- 登录后会自动同步账号里的已看片库；未登录时显示本机标记。副标题会明确当前是「已登录 · 账号同步」还是「本机记录」。
- v1.5 已删除「想看 / 片单」数据，旧版 `store.json` 里的 `want / collections` 字段读取时自动忽略；旧账号同步快照里的非 `watched` 条目也会被过滤。

---

## 6. 设置

### 6.1 账号（影牛站点 · 登录后自动同步）

入口：**设置 → 账号 → 登录影牛账号 → 登录 / 注册新账号**。

- 登录协议与网页版一致（CSRF + SHA-256 工作量证明 + 2 秒等待 + Cookie，详见 §8）。
- 旧会话 Cookie 自动清理重试（最多 3 轮）、多线程解 20 bits PoW、分阶段反馈（「正在登录…」「登录成功，正在读取账号数据…」）。
- 登录后自动：
  1. 解密钥匙圈订阅地址（如有）→ 读取订阅并与内置 40 源合并；
  2. `GET /settings/export.json` → 账号档案、**看过片库（只取 `status = watched`）**、观看进度；
  3. `POST /api/media/resolve` 批量补全豆瓣海报（并发等待 9.5 秒封顶，避免卡死）；
  4. 合并进本地库：关联种子条目 / 新建 `site:<id>` 站点作品，回填看过、评分（站点 1~5 分 ↔ 本地 10 分制）、短评、进度；
  5. 提示：`登录成功；已同步：X 部看过 · Y 条进度 · 40 个播放源 · 补全 N 张海报`。
- 设置里已登录卡片显示：用户名、看过数量、进度条数、播放源数量、上次同步时间；可「立即同步账号数据」「把播放源同步到账号」「查看看过片库」「用网页模式打开站点」「退出登录」。
- 自动同步：每次启动若距上次同步超过 5 分钟且已登录，后台静默同步一次；登录过期会提示重新登录。
- 写回账号（异步、失败不影响本地）：看过 / 取消看过、评分、短评、剧集进度（暂停 / 退出 / 每 30 秒）。
- 登录密码只用于本次运行期间加解密钥匙圈，**不落盘**。

### 6.2 播放源订阅

- 默认内置 **40 个公开苹果 CMS 影视源**（与影牛官方示例订阅同款：豪华 / U酷 / 金鹰 / 暴风 / 非凡 / 光速 / 红牛 / 魔都…），不需要任何配置。
- 「订阅播源」可填自己的订阅地址（普通 JSON / TVBox 配置，只取苹果 CMS 站点，最多 60 个），订阅源与内置 40 源**合并去重**（同一接口以订阅为准），不是替换。
- 登录后被墙 / 超时的源自动走站点转发 `GET /api/relay?url=…` 救回；每个源上次走通的路会记在内存。
- 「检测全部播放源」用《让子弹飞》逐个实测：直连 / 站点转发 / 无匹配 / 连接失败。
- 「清空找源缓存」：资源站更新后重新搜索。

### 6.3 数据源

| 设置项 | 默认值 | 说明 |
| --- | --- | --- |
| TMDB API Key | 空 | 可选，保留兼容；v1.5 的在线榜单 / 在线搜索不再依赖 TMDB |
| TMDB 接口地址 | `https://api.themoviedb.org/3` | 可选 |
| **海报图片地址（豆瓣源）** | `https://img1.doubanio.com/view/photo/s_ratio_poster/public/` | 仍是默认豆瓣源；留空保存 = 恢复豆瓣默认源；`ui/Img.java` 对 `*.doubanio.com` 自动带 `Referer: https://movie.douban.com/` 并把 `/s_ratio_poster/` 升级为大图 |

### 6.4 界面（适配电视 / 投影仪）

- 「界面缩放」：`标准 100%` / `大屏 115%` / `超大 130%`，选中立即重建界面并保存到 `ui_prefs`。
- 1080p 电视推荐 100%；投影仪 / 小尺寸电视 / 远距离观看可选 115% 或 130%。

### 6.5 其他

- 播放行为（自动连播下一集、记忆并续播、优先使用网页播放源、默认倍速 1.00×）。
- 手动播放源（兜底模板）、站点地址（默认 `https://mooviebox.c2v2.com`）、数据导出 `moovie-backup.json`。
- 「恢复内置数据」：重置本地看过标记、评分、播放源（不影响账号）。
- 「遥控器操作说明」「关于影牛 TV」（v1.5 更新说明）。

---

## 7. 遥控器操作（Android 9 电视 / 投影仪）

### 7.1 顶部 Dock（4 栏目）

`首页 ↔ 搜索 ↔ 看过 ↔ 设置`（左右循环）。

| 按键 | 内容区 | 顶部 Dock |
| --- | --- | --- |
| 上 | 行与行之间上移；到最顶部再按上 → 进入 Dock（落在当前栏目） | — |
| 下 | 行与行之间下移；滚动跟焦 | 回到当前页面内容（落在之前记下的焦点） |
| 左 / 右 | 行内 / 网格内移动；网格最左再按左进入 Dock 当前栏目 | 上一个 / 下一个栏目（循环） |
| OK | 进详情 / 播放 / 点按钮 | 进入该栏目，自动把焦点放到页面内容（首页「立即播放」、搜索首张卡、看过首张卡、设置首行） |
| 返回 | 弹层先关闭；非首页 → 回首页；首页再按退出 | 同左 |
| 菜单键 / 搜索键 | 直接去搜索页 | 同左 |
| 长按 OK | 海报卡直接标记看过（再长按取消；登录时写回账号） | — |

聚焦表现：Dock 栏目聚焦为白色玻璃胶囊 + 白色描边 + 放大 1.06×；当前栏目暖橙淡底 + 橙图标。海报卡聚焦：白色 4px 圆角描边 + 放大 1.065× + 上浮阴影，网格 / 横向行自动把聚焦卡滚到屏幕中间。

### 7.2 首页 / 搜索 / 看过 / 设置里的细节

- **首页**：初始焦点「立即播放」；下移依次是「查看详情」→ 继续观看 → 海报墙 6 列网格 → 热门行 → 高分口碑。
- **搜索**：初始焦点在「精选高分」第一张卡（或上次结果的第一张卡）；按「上」回到输入框 / 热词；输入框弹出的是系统输入法对话框，OK 确认。搜索提交后焦点落在第一张本地结果卡（没有本地结果时留在「搜索」按钮）；在线结果返回时不会抢焦点。
- **看过**：初始焦点在第一张卡；空状态焦点在「去搜索在线内容」。
- **设置**：初始焦点在第一行「登录影牛账号」；上下键逐行移动，OK 打开对应弹层。

### 7.3 弹层与播放器

- 弹层（选择播放源 / 选集 / 打分 / 输入 / 确认 / 检测结果）：打开后焦点自动落第一项，上下移动、OK 执行；聚焦有明显白色描边 / 暖橙高亮。
- 播放器：

| 按键 | 控制条隐藏 | 控制条显示 |
| --- | --- | --- |
| OK | 播放 / 暂停 | 点当前按钮 |
| ← / → | 快退 / 快进 10 秒 | 底部按钮间移动 |
| ↑ | 呼出控制条 | — |
| ↓ | 呼出控制条 | 收起控制条 |
| 菜单键 | 打开「选集」面板 | 同左 |
| 上一曲 / 下一曲 | 上一集 / 下一集 | 同左 |
| 返回 | 收起控制条 | 退出播放（保存进度并上报账号） |

播放器底部：`选集 / 倍速（0.75×~2×）/ 画面（适应、裁剪、拉伸）/ 音轨 / 字幕（可关）`；中央 152 正圆播放键 + 两侧 116 正圆 ±10 秒键；顶部标题 34 / 来源 21；加载提示为深底白字胶囊。进度每 5 秒存本地，登录后每 30 秒或暂停 / 退出时上报账号；失败自动换线最多 3 次并提示切换到的源。

---

## 8. 账号登录协议与账号同步细节

1. `GET /auth/login` 拿 `mv_csrf` Cookie、隐藏域 `_csrf`、`pow_token`（`login.<签发毫秒>.<难度bits>.<随机>.<签名>`）；旧 Cookie 导致 302 或页面缺字段时 `SiteSession.clearCookies()` 清整包重取，最多 3 轮。
2. 工作量证明：`challenge` = token 前 4 段，递增 `nonce` 使 `SHA-256(challenge + ":" + nonce)` 前 `bits` 位为 0（当前 20 bits）；多线程分块（2~8 线程，4096 一段），实测 1 秒内完成。
3. 等满 2.2 秒后 `POST /auth/login` 表单：`pow_token, pow_nonce, _csrf, redirect=/, email, password`，带 Cookie / Origin / Referer / `Accept: application/json`。
4. 成功保存会话 Cookie（`mv_session`、`mv_csrf`）与邮箱；失败显示站点原话（如「邮箱或密码不正确」）；只有「安全校验没有通过」才自动重取 PoW 重试一次。
5. 注册：只填邮箱，密码由站点邮件下发；同样解 PoW、等 2.2 秒、带蜜罐字段 `hp_trap` 留空提交。
6. 写接口统一由 `AccountSync.api()` 附带 Cookie、Origin、Referer、`X-CSRF-Token` 并合并 `Set-Cookie`。
7. 钥匙圈：`GET/PUT /api/keyring`，PBKDF2-HMAC-SHA256（310000 次）+ AES-256-GCM；409 冲突用服务器 `version` 重试一次。

v1.5 同步字段（`/settings/export.json`）：`email / username / uid / created_at / is_public / library[status=watched] / progress`。`wish`、`collections` 字段虽仍在站点导出里，但 App 主动忽略、不建条目、不同步、不写回；月度报告接口不再请求。

---

## 9. 数据与隐私

- 内置 28 部影片种子信息（16 电影 + 12 剧集，真实豆瓣海报与剧照已打包进 `assets`），首次启动写入本地库，断网也能浏览、标记。
- 在线数据来自影牛站点公开页面（榜单 / 搜索 / 详情）与 40 个公开苹果 CMS 源；无需登录即可搜索与播放（被墙源需登录后走站点转发）。
- 标记、评分、短评、进度、播放源、订阅地址、账号快照（仅档案 / 看过 / 进度）、豆瓣海报缓存、登录 Cookie、界面缩放偏好**全部只存在本机**（`/data/data/com.vipxintian.moovie/files/store.json` 与 `SharedPreferences`）；设置里可导出 JSON 备份。
- 登录密码只在本次运行内存中用于钥匙圈加解密，**不写盘、不进日志**；退出登录同时清除内存密码、Cookie、账号快照与找源缓存。
- 源码包内不含任何账号密码；联网验收测试凭据只从环境变量读，未设置自动跳过。

---

## 10. 源码结构与重新编译

源码在 `MoovieTV/`（交付包 `影牛TV-1.5-源码.zip`），纯 Java + 纯代码 UI（无 XML 布局），只依赖 `androidx.media3`（ExoPlayer 1.1.1）。

```
MoovieTV/app/src/main/java/com/vipxintian/moovie/
├── App.java
├── data/
│   ├── Media / UserState（已删 want）/ PlaySource / Resolver / Settings / Store（已删 Collection/want/片单方法，新增 linkCatalogMedia）
│   ├── Tmdb / DoubanPoster / Cms / BuiltinSources（内置 40 源）/ SiteSession / SourceHub（新增 Candidate.direct 与 putFound）
│   ├── SiteCatalog.java（v1.5 新增：影牛在线榜单 / 在线搜索 / 在线详情解析，canonicalize 并入本地库，保护种子 asset 图片）
│   ├── OnlineSearch.java（v1.5 新增：40 源并发搜索、匹配打分去重、转 Media 并预置直达线路缓存）
│   ├── AccountData.java（v1.5 精简：档案 + 只看过片库 + 进度）
│   └── AccountSync.java（v1.5 精简：export + 海报解析 + 看过/进度写回 + 钥匙圈）
├── net/    Http / Pow（多线程 PoW）/ SiteAuth（清 Cookie 重试 + 分阶段登录 + 钥匙圈）
└── ui/     D（主题/尺寸/界面缩放）/ U / AuroraBackdrop / NavIcon（4 个图标）/ Img / CardView / WideCardView /
            TvRow / Grid / SmartScroll / Btn / Sheet / SeekBarView / Page /
            MainActivity（顶部 Dock 4 栏目 + 遥控焦点流转）/
            HomePage（v1.5：在线 Hero + 继续观看 + 6 列真实海报墙 + 热门电影/剧集/综艺 + 高分口碑）/
            SearchPage（v1.5：输入/热词 + 在线片库 / 在线片源 / 本地片库三区整页滚动）/
            WatchedPage（v1.5 新增：看过片库，空状态跳搜索）/
            SettingsPage（v1.5 文案与账号弹层适配）/
            DetailActivity（v1.5：去想看/片单，在线条目自动补全详情）/
            PlayerActivity / WebPlayerActivity / Actions（在线片源直达线路）
```

v1.5 已删除：`DiscoverPage.java`、`WallPage.java`、`CollectionsPage.java`、`LibraryPage.java`、`StatsPage.java`、`ReportActivity.java`，AndroidManifest 中 `.ui.ReportActivity` 声明也已移除。

编译（JDK 11，Android SDK 33）：

```bash
export JAVA_HOME=/usr/lib/jvm/java-11-openjdk-amd64
export ANDROID_SDK_ROOT=/path/to/android-sdk
cd MoovieTV
gradle assembleRelease          # 产物 app/build/outputs/apk/release/app-release.apk
gradle testDebugUnitTest --tests "com.vipxintian.moovie.SiteCatalogTest" \
  --tests "com.vipxintian.moovie.AccountSyncTest" --tests "com.vipxintian.moovie.SmokeTest" \
  --tests "com.vipxintian.moovie.ShotTest" --tests "com.vipxintian.moovie.PlayerShotTest" \
  --tests "com.vipxintian.moovie.NewFeatureUiTest" --tests "com.vipxintian.moovie.DialogWebTest" \
  --tests "com.vipxintian.moovie.RepairUnitTest" --tests "com.vipxintian.moovie.CmsTest" \
  --tests "com.vipxintian.moovie.PlayProbeTest"
# 联网验收（可选）：
gradle testDebugUnitTest --tests "com.vipxintian.moovie.LiveTest.onlineCatalogChartsSearchAndDetailWork" \
  --tests "com.vipxintian.moovie.LiveTest.onlineSourceSearchReturnsDirectPlayableLines" \
  --tests "com.vipxintian.moovie.LiveTest.sourceHubFindsRealPlayableStreamsForMovieAndTv"
```

### 自带测试（Android 9 / API 28 Robolectric）

| 测试类 | 覆盖 |
| --- | --- |
| `SiteCatalogTest`(5，v1.5 新增) | 离线夹具解析：搜索卡片真实海报地址、`&amp;` 还原、电影详情（kicker/类型/年份/评分/简介/导演/主演/`og:image` 正片海报/`data-zoom` 16:9 剧照）、剧集详情把 movie 纠正为 tv；`canonicalize` 后能按 id 在 Store 找到（种子关联 / 在线独有新建） |
| `SmokeTest`(5) | 主界面 4 页面构建 + 布局 + 顶部 Dock 断言（`NAV == 首页/搜索/看过/设置`，左右循环 / 按下回内容 / 按上回 Dock）、28 部种子详情页、Android 9 检查、落盘 |
| `ShotTest`(1) / `PlayerShotTest`(1) | 1920×1080 原生渲染截图 14 张（v1.5 四页 + 海报墙 + 三区搜索结果 + 详情 + 播放器） |
| `AccountSyncTest`(4) | 真实账号 export.json 解析只保留 watched、合并入库（种子关联 + 站点作品 + 看过/评分/短评/进度 + 幂等 + 落盘）、40 源唯一性与订阅合并、账号快照往返（无 wall/report/collections/wish） |
| `NewFeatureUiTest`(3) | 设置页账号/订阅入口弹层；播放器 CMS 线路选集面板与切集；订阅状态持久化 |
| `DialogWebTest`(2) | 各类弹层、网页播放器 |
| `RepairUnitTest`(3) | 旧 Cookie 302 自动清 Cookie 重取 + PoW + 登录表单校验；多线程 PoW；豆瓣海报源默认/迁移/保留 |
| `CmsTest`(7) | 片名规范化 / 拆季 / 集名编号 / 线路解析 / 匹配打分 / 订阅与 TVBox / PoW |
| `PlayProbeTest`(1，联网) | 电影 / 电视剧 / 综艺找源与线路预检 |
| `LiveTest`(6，联网) | 登录协议；40 源找源（让子弹飞、狂飙）；官方示例订阅兜底；真实账号端到端（需环境变量）；**v1.5 新增：在线榜单（movie/tv/show 各 24）、在线搜索与《繁花》在线独有详情补全、40 源并发在线搜索直达线路** |

v1.5 实测记录（2026-12-17，构建机）：

- 离线 10 个测试类全部通过（exit 0），包括 `SiteCatalogTest`(5)、`AccountSyncTest`(4)、`SmokeTest`(5)、`ShotTest`、`PlayerShotTest`、`NewFeatureUiTest`(3)、`DialogWebTest`、`RepairUnitTest`、`CmsTest`、`PlayProbeTest`。
- 联网实测通过：影牛榜单 `movie=24 / tv=24 / show=24`；在线搜索命中《让子弹飞》《繁花》；《繁花》详情解析为 `tv | 2023 | 8.7 | 剧情 / 爱情`，海报升级为 `size=display`、16:9 剧照为 `size=original`（已修复 `&amp;` 实体转义）；40 源并发搜索《让子弹飞》命中 1 部 3 条线路并生成直达线路缓存；`SourceHub.findSync` 对《让子弹飞》找到 14 条候选、《狂飙》找到 10 条候选。
- 14 张 1920×1080 截图逐张目检：Dock 仅 4 栏目、Hero + 继续观看 + 6 列真实海报墙、三区搜索结果（整页滚动无遮挡）、看过、设置、详情页无「想看 / 片单」按钮、播放器正常。

---

## 11. 已知限制与排查建议

- **未在真实 Android 9 电视上做实机硬解验证**（构建机无设备 / KVM）：界面与遥控焦点用 Robolectric API 28 验证并逐张检查 1920×1080 截图；实际播放解码取决于资源站编码与电视芯片（H.264/AAC 基本没问题，H.265 需电视支持）。
- **在线片库依赖影牛站点结构与可用性**：如果站点改版（HTML 类名变化）或网络不可达，首页会自动回退到内置 28 部真实海报，搜索结果里的「在线片库」会提示未找到；此时仍可用「在线片源（40 源）」搜片播放。站点签名海报地址由站点返回，App 不做改写（改 `size` 参数会被站点 403）。
- **在线片源结果的速度受资源站波动影响**：并发搜索总时限约 9 秒，超时的源会放弃但不影响已返回结果；如果只看到 1~2 个结果，可点「搜索」重试或检查设置里的订阅源。
- **在线片库详情页没有分集/播放流**：剧集只有标题、年份、类型、简介、导演主演、海报 / 剧照与季集数提示；点播放后由 40 源按片名找线路，选集以资源站线路为准（播放器内可按菜单键切集 / 换线）。想要「点一下立刻列出多条线路」——用「在线片源」区的结果。
- **站点 HTML 结构若后续改版**，`SiteCatalog` 的解析规则需要同步更新；解析失败时均安全返回空列表，不会崩溃。
- **豆瓣海报防盗链 / 反爬**：本机 `Img` 对 `*.doubanio.com` 已带 `Referer`；未登录时的豆瓣 `subject_suggest` 在部分机房 IP 会被豆瓣 302 到安全验证页，家庭宽带通常正常。在线片库的海报直接走影牛签名图，不依赖豆瓣直连。
- **旧的想看 / 片单 / 统计 / 月度报告已删除**：如果你之前在网页端维护了片单、想看列表，v1.5 App 不再显示和同步它们（账号本身的数据不受影响，网页端仍可见）；`store.json` 里旧字段不会报错，只是不再读取。
- **资源站失效**：内置 40 源来自公开苹果 CMS 采集接口，可用性随资源站自身变化；设置里「检测全部播放源」可看每个源状态，或换自己的订阅地址。
- **登录失败排查**：① 确认电视系统日期时间准确（影响 PoW / Cookie 有效期）；② 设置里退出登录后重新登录一次；③ 仍失败可用「用网页模式打开站点」在电视 WebView 内直接登录 / 注册；④ 登录过期提示时重新登录即可。
- **播放失败排查**：① 换一条线路（在线片源直达结果一般有 1~3 条线路）；② 播放器内按菜单键换源 / 切集；③ 若某些 ts 分片走非标准端口（`:65`、`:18443` 等）被路由器拦截，换一条线路；④ 检查电视网络是否能访问外网；⑤ 设置里登录账号后，被墙的源会自动走站点转发。
- **界面偏小 / 偏大**：设置 → 界面缩放切 115% / 130% / 100%；个别电视系统字体缩放可能导致换行差异，可先用 100% 标准档。
- 源码包与截图中不包含任何真实账号、密码或 Cookie。
> （注：部分内容由豆包 AI 生成）
