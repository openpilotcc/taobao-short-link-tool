# 淘宝链接精简器 (Taobao Short Link Tool)

![License](https://img.shields.io/badge/License-MIT-green)
![Static](https://img.shields.io/badge/%E7%BA%AF%E9%9D%99%E6%80%81-%E6%97%A0%E5%90%8E%E7%AB%AF-orange)
![Free](https://img.shields.io/badge/%E5%85%8D%E8%B4%B9-%E6%97%A0%E5%B9%BF%E5%91%8A-blue)

> 🔗 GitHub：**https://github.com/openpilotcc/taobao-short-link-tool**

免费、开源、纯静态的小工具：粘贴很长的淘宝 / 天猫商品链接（或整段分享文字），
自动提取商品 ID、去掉 `spm / scm / pvid` 等全部跟踪参数，生成**最短且可正常打开的链接**，一键复制。
若原链接带已选规格（`skuId`，即颜色 / 尺码等选项），会原样保留到最短链接里。

## ✨ 功能特性

- ✂️ **一键精简** — 去除几十个跟踪与推荐参数，链接通常缩短 70%–90%，且完全能正常打开
- 🏷️ **保留已选规格（skuId）** — 对方打开就是你选中的那个颜色 / 尺码
- 📱 **全链接支持** — 电脑版 / 手机版 / 天猫 / 天猫香港
- 📝 **整段分享文字** — 含中文、表情的淘口令式分享直接粘贴，自动挑出网址
- 🧹 **多链接去重** — 一次粘贴多条，相同商品与规格自动合并
- 🛡️ **隐私优先** — 纯浏览器本地运行：无后端、无统计、无 Cookie、不上传任何数据

## 🚀 本地使用

**双击 `index.html`** 用现代浏览器（Chrome / Edge / Firefox / Safari）打开即可，无需安装任何东西。

```
粘贴：https://item.taobao.com/item.htm?spm=a1z10.5-c-s.w4002-xxx&id=654321098765&pvid=abc&skuId=5123456789012&ns=1&shareurl=true
输出：https://item.taobao.com/item.htm?id=654321098765&skuId=5123456789012
```

## 🛳️ 部署到服务器（宝塔面板）

详见 [`deploy/部署教程-宝塔面板.md`](deploy/部署教程-宝塔面板.md)。
最省事的方式：把 `taobao-short-link-site.zip` 上传到站点目录（如主站的 `/tool/` 文件夹）解压即完成，纯静态、无需 PHP / 数据库。

`deploy/` 内还包含：品牌 404 页、favicon、robots.txt、sitemap 片段、nginx 配置示例。

### 🔧 部署前请替换占位域名

页面 SEO 信息（canonical、JSON-LD 结构化数据、OG 标签、面包屑链接）按占位域名
`https://your-domain.com/tool/` 预置。部署到自己的网站时，在 `index.html` 里
**搜索 `your-domain.com` 全部替换**成你的实际域名（含 `/tool/` 路径，约 9 处），
sitemap 片段与部署教程同步替换。若部署在域名根目录，把 `/tool/` 一并去掉即可。

## 📁 目录结构

```
taobao-short-link/
├─ index.html                  工具本体（本地双击即用 = 生产版）
├─ LICENSE                     MIT 开源许可
├─ README.md
├─ taobao-short-link-site.zip  宝塔部署包（解压到站点目录即完成部署）
└─ deploy/
   ├─ index.html               生产版页面（与根目录 index.html 相同）
   ├─ 404.html                 品牌 404 页
   ├─ favicon.svg              站点图标
   ├─ robots.txt               仅域名根目录部署时生效
   ├─ sitemap-fragment.xml     合并进主站 sitemap 的 <url> 片段
   ├─ nginx-example.conf       nginx 可选优化配置（子目录 / 独立站点两种场景）
   └─ 部署教程-宝塔面板.md
```

## 🔍 工作原理

淘宝长链接里的 `spm / scm / pvid / utkn / bxsign` 等参数全是跟踪与推荐参数，
商品身份只有一个 `id`（已选规格是 `skuId`）。本工具提取二者后重建规范地址：

- 淘宝 → `https://item.taobao.com/item.htm?id=xxx`
- 天猫 → `https://detail.tmall.com/item.htm?id=xxx`
- 天猫香港 → `https://detail.tmall.hk/item.htm?id=xxx`

## ⛔ 不支持（会给出明确提示）

- `m.tb.cn` / `e.tb.cn` 短链还原 —— 需联网由淘宝跳转，工具会提示先打开短链、复制地址栏真实链接后再粘回来
- 纯淘口令（如 `¥AbCdEf¥`）
- 店铺页 / 活动页 / 搜索页（没有商品ID）

## ⚠️ 免责声明 / Disclaimer

**中文：**

1. 本项目为独立的 URL 参数清理工具，与淘宝、天猫、阿里巴巴集团及其关联公司**无任何隶属、合作或授权关系**；「淘宝」「天猫」等名称与商标仅作描述性使用，归其权利人所有。
2. 本工具**不采集、不上传、不存储**任何用户数据：所有解析均在用户自己的浏览器本地完成，项目本身没有后端服务器、没有数据库、没有统计脚本。
3. 本工具仅对用户**自行粘贴**的链接做参数精简，**不提供、也不得被用于**规避任何平台的安全机制、反爬虫措施、登录验证或业务风控。
4. 本项目按「现状」（AS IS）提供，不附带任何明示或默示的担保。因使用本工具产生的任何直接或间接损失（包括但不限于链接失效、交易纠纷、账号风险），由使用者自行承担，作者与贡献者不承担任何责任。
5. 使用者应自行确保对本工具的使用符合所在地法律法规及相关平台的服务条款。
6. 若权利人认为本项目涉嫌侵权，请提交 Issue 告知，我们将第一时间核实并妥善处理。

**English:**

This project is an independent URL-parameter cleaner and is **not affiliated with, endorsed by, or sponsored by Taobao, Tmall, or Alibaba Group**. All related trademarks belong to their respective owners; they are used here for descriptive purposes only. The tool runs entirely in the user's browser — it collects, uploads, and stores nothing — and provides no means to bypass any platform's security, anti-bot, or risk-control mechanisms. The software is provided "AS IS", without warranty of any kind; use it at your own risk. The authors and contributors shall not be liable for any damages arising from its use. See [LICENSE](LICENSE) (MIT).

## 📄 开源许可

[MIT License](LICENSE) — 任何人都可以免费使用、复制、修改、合并、发布、分发、再许可与商用，只需保留版权与许可声明。
