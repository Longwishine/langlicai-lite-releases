<div align="center">

<img src="assets/app-icon.png" width="108" height="108" alt="浪理财 Lite 图标" />

# 浪理财 Lite · LangLiCai Lite

**零自建后端 · 原生 Android 24·7 全天候投资组合看板**

美股 S&P 500 & 沪深全 A 前 500 双市场热力图 · Liquid Glass 液态玻璃交互 · `.llpatch` 毫秒级增量热更新

<p>
  <a href="https://github.com/Longwishine/langlicai-lite-releases/releases/latest">
    <img src="https://img.shields.io/github/v/release/Longwishine/langlicai-lite-releases?style=for-the-badge&color=16a34a&label=Latest%20Release" alt="Latest Release" />
  </a>
  <img src="https://img.shields.io/badge/Android-8.0%2B%20(API%2026--35)-3ddc84?style=for-the-badge&logo=android&logoColor=white" alt="Android 8.0+" />
  <img src="https://img.shields.io/badge/Architecture-Zero%20Backend-2563eb?style=for-the-badge" alt="Zero Backend" />
  <img src="https://img.shields.io/badge/OTA-.llpatch%201~3MB-9333ea?style=for-the-badge" alt="llpatch OTA" />
</p>

<p>
  <a href="https://github.com/Longwishine/langlicai-lite-releases/releases/latest"><strong>📥 下载最新 APK</strong></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://github.com/Longwishine/langlicai-lite-releases/releases"><strong>📦 查看历史版本与补丁</strong></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://github.com/Longwishine/langlicai-lite-releases/releases/latest/download/latest.json"><strong>📡 实时更新清单 (latest.json)</strong></a>
</p>

<br />

<img src="assets/hero-showcase.png" width="100%" alt="浪理财 Lite · 产品全景展示" />

</div>

---

## ✨ 为什么选择浪理财 Lite？

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🔥 双市场 500/500 全景热力图</h3>
      <ul>
        <li><strong>全部美股</strong>：完整收录 500 家标普 500 成分股，GICS 三级行业（11 / 25 / 128）逐层钻取。</li>
        <li><strong>沪深全 A 前 500</strong>：按实时总市值纳入前 500 大 A 股（含长鑫科技、宇树科技-W、燧原科技-U 等新股），东财三级中文行业（26 / 74 / 138）。</li>
        <li><strong>双 500/500 高清圆形图标</strong>，10~16 线程并发秒开，支持 <code>1D / 5D / 10D / 5分钟 / 本周 / 本月 / 年初至今</code>，加载后每 <strong>4 秒</strong>自动实时刷新。</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>🌐 24·7 全天候多源行情引擎</h3>
      <ul>
        <li><strong>零自建服务器</strong>：全部行情、分时、K 线、汇率与财经快讯由客户端直连公开数据源，账本与缓存 100% 本地持久化。</li>
        <li><strong>智能时段无缝接力</strong>：常规盘中直连腾讯行情；美股盘前/盘后/夜盘接力 <strong>百度股市通 → 东财 → TradingView BOATS</strong>；周末/休市接入 <strong>Trade.xyz → Binance TradFi → Polymarket</strong>。</li>
        <li><strong>国内网络自适应</strong>：冷启动检测到中国大陆 IP 自动切至「只看盘中」保障秒开体验。</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>📰 市场消息 & 环球市场</h3>
      <ul>
        <li><strong>5 大快讯源并发聚合</strong>：直连 <strong>华尔街见闻 · 金十 · 财联社 · 同花顺 · 腾讯自选股</strong>，支持「持仓相关 / 全部快讯 / 收藏」三频道滑动、跨频道搜索、关注词筛选与端侧财经英译中。</li>
        <li><strong>智能胶囊联动</strong>：自动识别快讯提及的持仓股票与国家/地区，点击胶囊直达标的 K 线速览或对应市场指数。</li>
        <li><strong>环球市场天气</strong>：覆盖六大洲主流指数、平面几何国旗、九档市场天气评分与双指缩放世界地图。</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>🫧 原生 Liquid Glass 液态玻璃交互</h3>
      <ul>
        <li>Android 13+ 启用 GPU <strong>AGSL <code>RuntimeShader</code></strong> 光学折射、Vogel 盘高斯磨砂与色彩色散；低版本自适应 <code>RenderEffect</code> 与快速模糊。</li>
        <li>内置真实阻尼谐振弹簧（vsync 驱动、静止零 CPU 占用），赋予悬浮底栏、按钮、滑块开关与弹窗细腻的弹性物理手感。</li>
        <li>全界面完整适配 <strong>深色 / 浅色双主题</strong> 与 <strong>折叠屏内外屏自适应排版</strong>。</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>📊 持仓、自选与 9:16 高清分享卡</h3>
      <ul>
        <li><strong>MyHoldings & MyPicks Watchlist</strong>：自动锁定加入时点外显报价作为自选基准，支持紧凑/宽松视图与时段图标化。</li>
        <li><strong>7 档组合走势</strong>：<code>5分钟 / 1小时 / 全天 / 5日 / 日K / 周K / 月K</code> 加权汇总与成本虚线参考。</li>
        <li>一键导出 <code>9:16</code> 金属质感分享卡（持仓、自选、走势、已实现收益、热力图、环球市场天气），支持 OneDrive 签名云备份。</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>🚀 纯云端 <code>.llpatch</code> 增量热更新</h3>
      <ul>
        <li>基于 <strong>GitHub Actions</strong> 全自动签名出包、桥梁链校验与毫秒级发布，彻底告别本机打包依赖。</li>
        <li>字节级 <code>LLPATCH1</code> 差分仅 <strong>1~3 MB</strong>（完整包的 2%~7%），App 内一键覆盖升级，持仓流水零上传、零丢失。</li>
        <li>每次覆盖升级冷启动自动弹出图文并茂的 <strong>What's New</strong> 亮点介绍，新功能一目了然。</li>
      </ul>
    </td>
  </tr>
</table>

---

## 📱 实机演示：直板手机 & 折叠屏自适应

<div align="center">
  <img src="assets/live-devices.jpg" width="100%" alt="直板手机与折叠屏实机演示" />
</div>

> **同套原生代码自适应双形态**：展开折叠屏后首页代币池自动扩展为宽屏多列滚动，总资产与收益网格等比舒展，底部 **Liquid Glass** 悬浮导航栏实时采样模糊底层卡片内容。

---

## 🗺️ 双市场热力图实机一览

<div align="center">
  <img src="assets/heatmap-live.jpg" width="100%" alt="标普 500 与沪深全 A 前 500 实机热力图展示" />
</div>

> 热力图左上角支持一键点击轮换 **「美股 ⇄ 沪深 ⇄ 持仓」**；A 股方块在任何面积下均优先以高清品牌图标与公司名呈现，告别密密麻麻的 6 位数字代码。

---

## ⚡ 零后端架构与 `.llpatch` 增量热更新

```mermaid
flowchart LR
    subgraph App["📱 浪理财 Lite 客户端（无自建后端）"]
        Ledger["本地 SQLite 账本<br/>& 隐私持仓"]
        UI["Liquid Glass UI<br/>热力图 · 走势 · 市场消息"]
        Updater["内置热更新器<br/>验签 · 合并 · 覆盖安装"]
    end

    subgraph Feeds["🌐 公开行情与资讯直连"]
        CN["A股 / 港股 / 美股常规<br/>腾讯行情 · K 线 · 分时"]
        EXT["美股延长时段 & 周末<br/>百度 · 东财 · BOATS · PERP"]
        NEWS["5 大财经快讯 & 环球指数<br/>见闻 · 金十 · 财联社 · 同花顺 · 腾讯"]
    end

    subgraph OTA["🚀 公开增量发布通道"]
        JSON["latest.json<br/>（零缓存直连清单）"]
        PATCH["~1–3 MB .llpatch<br/>（桥梁链全覆盖）"]
    end

    CN & EXT & NEWS --> UI
    Ledger --> UI
    JSON --> Updater
    PATCH --> Updater
```

### 为什么更新包只有 1~3 MB？

| 特性 | 说明 |
| --- | --- |
| **字节级差分（`LLPATCH1`）** | 仅对变化的 DEX 与资源做 `bsdiff4` 差分，保留原有高清图标与未变字节，升级包体积仅为完整 APK（~45 MB）的 **2%~7%**。 |
| **桥梁链（Bridge Chain）** | 通过历史桥梁节点连接，无论你停留在 `v1.1.x`、`v1.2.x` 还是 `v1.3.x`，均可在 App 内 **自动跳转接力** 升至最新版，无需卸载重装。 |
| **端侧安全校验** | 所有 `.llpatch` 均附带原签名私钥校验与目标 APK SHA-256 逐字节比对，合成后与官方完整包比特级一致；账本、自选与缓存全程零上传。 |

---

## 📥 下载与更新指南

### 首次安装
1. 前往 [**Latest Release**](https://github.com/Longwishine/langlicai-lite-releases/releases/latest) 下载 `langlicai-lite-<version>.apk`。
2. 在 Android 8.0+ 设备上允许安装未知来源应用并完成安装。

### 已有版本升级（推荐）
- 打开 **「浪理财 Lite → 数据 → 检查更新」**，App 会自动匹配当前版本号下载对应的 `.llpatch` 增量补丁并在本地合并安装，原有持仓流水与自选数据完整保留。

---

## 🆕 最新版本动态（`v1.3.12fix2`）

- **双市场 500/500 图标满格覆盖**：补齐长鑫科技（`688825`）、宇树科技-W（`688836`）、燧原科技-U（`688801`）、嘉立创（`001232`）、粤芯半导体-U（`301660`）5 枚圆形友好高清图标，首页沪深代币池扩至 **515 只**。
- **全热力图高并发秒开**：直读腾讯行情内置 `5D / 10D / 年初至今 / A股 5 分钟` 涨跌幅实现 0ms 秒出；`本周 / 本月` 升级 16 线程并发轻量 K 线；常规行情 10 线程单波全并发。
- **4 秒实时自动刷新**：热力图加载完成后每 **4 秒**自动刷新一次，盘中颜色跃动更及时。

> 更多历史版本记录与下载文件请查看 [**Releases 页面**](https://github.com/Longwishine/langlicai-lite-releases/releases)。

---

<div align="center">

<sub>本仓库仅用于公开发布 <strong>浪理财 Lite</strong> Android 安装包与 <code>.llpatch</code> 增量更新补丁，不包含源码。<br />所有行情数据均来源于公开市场接口，仅供参考，不构成任何投资建议。</sub>

</div>
