# DeepSeek Usage+ — 用量页增强仪表盘

> 本项目基于 [DeepSeek Usage+](https://greasyfork.org/zh-CN/scripts/578066-deepseek-usage-%E5%AE%98%E6%96%B9api%E7%94%A8%E9%87%8F%E9%A1%B5%E5%A2%9E%E5%BC%BA%E4%BB%AA%E8%A1%A8%E7%9B%98) 修改扩展，为 DeepSeek API 用量页（platform.deepseek.com/usage）注入完整的数据分析仪表盘，并可在对话页快速跳转。

[![Version](https://img.shields.io/badge/version-1.38.27-blue)]()
[![License](https://img.shields.io/badge/license-MIT-green)]()
[![Tampermonkey](https://img.shields.io/badge/Tampermonkey-supported-orange)]()

## ✨ 项目亮点

- **一键安装，开箱即用**：Tampermonkey 用户脚本，安装即可在用量页看到扩展面板，无需任何配置
- **订阅推送**：支持定时向钉钉/飞书/企业微信 Webhook 推送用量报告（Markdown 或截图+ImgBB/PicGo/自建 Lsky Pro 图床），无需后端服务；支持多订阅、批量管理、多 Key 筛选、多选删除
- **区间聚合汇总**：顶部「起 / 止」双月份下拉框任选统计区间，整个面板统一按该区间聚合；区间累计费用、月均、最高消费月、区间累计 Token、均价、钱包余额，一目了然
- **交互图表驱动分析**：基于 ECharts 实现模型分布、Key 费用分布、每日费用明细、每日总费用与 Token、月度费用与 Token 趋势等交互图表
- **Key 级明细账单**：支持从 DeepSeek 导出 ZIP 导入 Key 级别的用量和费用数据，含堆叠条形图和模型细分
- **区间选择与自动刷新**：顶部「起 / 止」双下拉框切换统计区间（默认当年 1 月 → 当前月），支持 关 / 1分钟 / 5分钟 / 10分钟 / 30分钟 的可选自动刷新，按钮上直接显示当前设置的刷新间隔
- **按月缓存，减少重复请求**：历史月份数据不可变 → 永久缓存；当前月 5 分钟 TTL 缓存，「清除缓存」按钮对全部数据缓存生效
- **灵活的图表开关**：各图表区块可独立显示/隐藏，支持记忆
- **原生内容开关**：可隐藏页面原有内容，仅显示扩展面板；切到原始视图后右下角出现「扩展视图」浮窗按钮，随时切回扩展面板（已修复旧版隐藏后面板内按钮一并隐藏、切不回来的问题）
- **中文开发者优化**：万位分割（中文数字习惯）、CNY 金额格式化、全中文标签
- **自动主题适配**：跟随 DeepSeek 页面明/暗模式自动切换图表配色；也可用头部「主题」按钮强制浅色/深色。深色适配覆盖主面板、悬浮菜单（自动刷新/Key 筛选下拉）、订阅管理面板与报告预览、推送截图，以及全部原生下拉框（含弹出选项列表）

## 📦 安装

### 前提条件
浏览器需安装 [Tampermonkey](https://www.tampermonkey.net/) 扩展（Chrome / Edge / Firefox 均支持）。

### 安装方式

**方式一 — 直接使用（推荐）**

1. 在 Tampermonkey 中创建新脚本
2. 将 [`DeepSeek Usage.txt`](./DeepSeek%20Usage.txt) 的全部内容粘贴进去
3. 保存（`Ctrl+S`）并启用

**方式二 — 从 GitHub 原始链接安装**

```bash
# 将以下地址粘贴到浏览器中，Tampermonkey 会自动弹出安装页面：
# https://raw.githubusercontent.com/你的仓库/main/DeepSeek%20Usage.txt
```

## 🚀 快速开始

1. 安装脚本后，打开 [platform.deepseek.com/usage](https://platform.deepseek.com/usage) 并登录
2. 在"每月用量"表格下方会自动出现 **扩展用量** 面板
3. 面板包含：
   - **汇总卡片**：区间累计费用（含月均）、区间累计 Token、最高消费月、平均费用（每百万 Token）、钱包余额
   - **趋势图表**：模型分布、Key 费用分布与每日曲线、每日总费用与 Token、月度费用与 Token 趋势（支持显示/隐藏）
   - **模型明细表与分布图**：每个模型的请求数、Tokens、缓存命中、费用
   - **Key 明细**：从 DeepSeek 导出 ZIP 导入，支持按 Key/按模型统计，可折叠表格
4. 使用顶部「起 / 止」双下拉框切换统计区间，点击 **自动刷新** 可设置定时刷新

## 🧭 功能详解

### 汇总指标（按所选区间聚合）
| 指标 | 说明 |
|------|------|
| 区间累计费用 | 所选区间内所有月份费用之和，副标题显示月均 |
| 区间累计 Token | 所选区间内所有月份 Token 用量之和，副标题显示区间范围与月数 |
| 最高消费月 | 区间内费用最高的月份及其金额 |
| 平均费用 | 每百万 Tokens 的均价，细分输入 / 输出 |
| 钱包余额 | 账户 CNY 余额（普通钱包 + 赠送钱包），与所选区间无关 |

### 交互图表
| 图表 | 类型 | 作用 |
|------|------|------|
| 模型分布 | 环形图 | 各模型 Token 占比（Top 8） |
| Key 费用分布 | 堆叠水平条形图 | 各 API Key 或各模型的未缓存 / 缓存 / 输出费用 |
| 每日费用明细 | 折线图 | 各 Key 每日费用曲线，支持按 Key 筛选 |
| 每日总费用与 Token | 折线图 | 每日总 Token 与费用趋势 |
| 月度费用与 Token 趋势 | 双轴柱+折线 | 跨多月的费用柱状（柱顶标注当月费用）与 Token 折线，支持自定义起止月份 |
- 每日费用明细、每日总费用与 Token、月度趋势三张折线图**横轴绘图区宽度对齐**（统一 grid 边距），多图并排时左右边缘一致更美观
- 三张折线图 Y 轴均改为 **4 刻度自适应**（splitNumber），轴顶贴近实际最大值，消除峰值上方的空白区域

### 区间聚合与月度趋势
- **整个面板按区间聚合**：原先独立的「月度统计」区块已并入主面板，顶部「起 / 止」双下拉框即为全面板的统计区间，不再有两套范围控件
- 默认区间为**当年**（1 月 → 当前月），可任意设置起止月份（往前推 3 年，不含未来月份）；起晚于止时自动交换校正
- 下拉框月份选项按**当前月向历史倒序**排列，当前月置顶，便于快速选择
- 区间内各月数据由 `loadRange()` 逐月拉取后聚合：模型 / Key / 每日明细跨月合并，费用按币种合并，日期统一补齐为 `YYYY-MM-DD`
- 面板底部的「月度费用与 Token 趋势」双轴图（费用柱 + Token 折线，柱顶标注当月费用）由聚合结果 `monthlySeries` 驱动
- 3 并发限流拉取，单月请求失败降级为 0，不影响区间内其余月份

### 数据缓存策略
为减少重复请求，脚本按月份缓存用量数据（`localStorage`，键 `dsapi_plus_month_cache`）：

| 月份类型 | 缓存策略 | 原因 |
|----------|----------|------|
| 历史月份（早于当前月） | **永久缓存**，永不过期 | 历史月份数据不会再变化 |
| 当前月份 | **5 分钟 TTL** | 当月数据在持续变动，需保证一定新鲜度 |

- 切区间 / 刷新时逐月命中缓存，仅未缓存或已过期的月份才发起网络请求
- 「清除缓存」按钮会同时清除按月用量缓存与各项设置缓存，清除后自动重新加载页面

### 顶部工具栏
| 功能 | 说明 |
|------|------|
| 区间选择 | 「起 / 止」两个下拉框设定统计区间，改选后数据实时刷新 |
| 订阅 | 点击弹出订阅管理面板，可创建定时推送配置（Webhook / 剪贴板 / 面板预览） |
| 模型用量 / Key明细 / 每日明细 | 开关按钮，独立控制各区块显示/隐藏，状态持久化 |
| 显示原生内容 | 切换 DeepSeek 页面原有内容的显示/隐藏；切到原始视图后右下角出现「扩展视图」浮窗按钮，可随时切回扩展面板 |
| 自动刷新 | 下拉选择：关→1分钟→5分钟→10分钟→30分钟，启用时绿色高亮，按钮直接显示当前间隔 |
| 刷新 | 手动刷新全部数据（用量 + Key 明细） |
| Key 筛选 | 在 Key 明细区域支持多选筛选 Key；「全选当前 Key」只选中当前列表，「后续新增 Key 自动选中」可单独开启，选择状态持久化 |
| 主题切换 | 头部按钮三态循环：跟随站点 → 浅色 → 深色，作用于整个用量页面；强制态绿色高亮并持久化 |

### Key 明细（高级功能）
- 点击 **刷新** 按钮自动调用 DeepSeek 导出接口下载月度 ZIP
- 解压并解析其中的 `amount-*.csv` 文件，先按 (Key, 模型) 二元组精确聚合，再汇总到 Key 级别
- 支持缓存命中/未命中的费用拆分
- 表格可折叠，图表高度自动适配
- **按模型统计**：开启后表格展示各 Key 下按模型细分的子行，图表切换为模型级堆叠条形图
- **Key 筛选**：支持多选、全选当前 Key 和清空选择；可单独开启后续新增 Key 自动选中，展示数据、费用分布图和每日曲线图同步过滤
- 数据自动记忆（localStorage），切换页面后自动恢复

### 对话页快捷入口
在 [chat.deepseek.com](https://chat.deepseek.com) 页面左上角，工具栏中会出现一个柱状图图标按钮，点击即可在新窗口打开 API 用量页。

### 订阅推送（新功能）
在扩展用量面板顶部工具栏新增 **订阅** 按钮，支持定时推送用量报告：

- **接收方式**：钉钉 / 飞书 / 企业微信 Webhook、复制到剪贴板、面板内预览
- **内容格式**：Markdown 文本或截图（自动上传 ImgBB / PicGo / 自建 Lsky Pro 图床，在消息中嵌入图片链接）
- **图床集成**：截图模式下可选择 ImgBB（国际）、PicGo（国内推荐）或**自建 Lsky Pro**。自建 Lsky 需填写站点地址（如 `https://lsky.example.com`）与 API Token，采用 Bearer 认证，关闭游客上传与注册后仍可正常出图。上传失败自动降级为 Markdown。首次跨域请求需在 Tampermonkey 弹窗中允许该域名。
- **发送频率**：间隔（自定义分钟数）、每天、每周、每月
- **统计区间**：指定报告统计哪段时间，可选「跟随面板 / 当前月 / 上月 / 近 3 月 / 近 12 月 / 本年至今 / 自定义区间」
  - 自定义区间的起止各自可选「固定月份」或「当前月（自动滚动）」，例如 `2026年8月 ~ 当前月`
  - 配置为 `2026年8月 ~ 当前月` 后，9 月统计 8~9 月、10 月统计 8~10 月，跨月自动滚动，无需回改配置
- **内容定制**：可选择包含费用摘要、当日明细、月度明细，并设置 Top N Key 数量
- **Key 筛选**：可针对特定 API Key 生成报告
- **定时触发**：页面打开期间按设定频率自动检查并推送
- **跨月自动更新**：每次发送都按「发送那一刻」重新解析区间，页面长期挂着跨月后也会自动统计到新月；「当日明细」始终展示真实今天，统计区间不含当前月时会自动补拉当月数据
- **无需后端**：直接使用浏览器 fetch 调用 Webhook URL，飞书/钉钉/企微均支持 CORS

## 📁 项目结构

- `DeepSeek-Usage.user.js` — 用户脚本主文件（约 7000 行），包含全部逻辑、样式、模板和图表配置
- `DeepSeek-Usage.meta.js` — Tampermonkey 元数据头文件

## 🛠️ 技术架构

| 依赖 | 用途 |
|------|------|
| [ECharts 5.6](https://echarts.apache.org/) | 交互图表渲染（SVG 模式） |
| [JSZip 3.10](https://stuk.github.io/jszip/) | 解压 DeepSeek 导出的 ZIP 文件 |
| [html2canvas 1.4](https://html2canvas.hertzen.com/) | 报告截图生成（按需动态加载） |
| Tampermonkey `@require` | CDN 加载上述库 |
| MutationObserver | 监听页面变化自动刷新 |
| History API 拦截 | 感知 SPA 路由变化 |

### 脚本运行机制
1. 通过 `@match` 匹配 `platform.deepseek.com/*`
2. 自动从 `localStorage` / `sessionStorage` 中提取登录 Token
3. 调用 `usage/amount`、`usage/cost`、`users/get_user_summary` 三个 API 获取数据
4. 智能适配 API 响应格式（`biz_data` 解包、字段名自动匹配）
5. 将数据渲染为 HTML 仪表盘 + ECharts 图表

## ❓ 适用场景

- **API 重度用户**：需要实时追踪 DeepSeek API 调用量和费用
- **多 Key 管理**：通过导入 Key 明细，分析各 API Key 的使用和费用分布
- **缓存策略优化**：观察缓存命中率趋势，调整 Prompt 设计以降低成本
- **预算控制**：通过均价和余额估算，预判可用调用量

## 🧪 开发

该脚本是纯前端用户脚本，无需构建工具。修改后直接保存并刷新页面即可生效。

```bash
# 本地开发时，在 Tampermonkey 中指向本地文件
# 或通过 @require file:// 引入（需在 Tampermonkey 设置中开启文件 URL 访问）
```

## 🤝 贡献

欢迎提交 Issue 和 PR。

### 开发指引
- 核心逻辑入口：`boot()` → `installRouteObserver()` → `bootUsage()` / `bootChatButton()`
- 数据获取：`loadRange(start, end)` → 逐月 `loadMonthData()`（带按月缓存）→ `fetchJson()` 调用 `usage/amount`、`usage/cost`、`users/get_user_summary` 三个 API 端点
- 数据归一化：`normalizeSummary()` / `normalizeAmount()` / `normalizeCost()`
- 面板渲染：`buildPanelData()` → `renderPanel()` → `initCharts()`
- Key 明细导入：`fetchKeyDetailFromExport()` → 下载 ZIP → JSZip 解压 → `parseCSV()` 解析 → 聚合展示
- 订阅推送：`sendSubscriptionReport()` → `buildMarkdownReport()` / `captureReportScreenshot()` → `sendToWebhook()` / `copyReportToClipboard()`

### 待改进
- Key 明细导入目前依赖页面上的导出 ZIP 接口，速度较慢
- 缺少单元测试

## 📝 License

MIT

---

*为 DeepSeek API 用户打造的开源用量分析工具。*
