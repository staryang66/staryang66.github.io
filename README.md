# SMT 生产 MES 系统（GitHub Pages 版）

线上地址：https://staryang.cc.cd

## 部署信息

| 项目 | 值 |
|---|---|
| 仓库 | https://github.com/staryang66/staryang66.github.io |
| 分支 | main |
| 域名 | staryang.cc.cd |
| DNS | 4 条 A 记录 → GitHub Pages IP，Cloudflare 代理（橙云） |
| HTTPS | Cloudflare 边缘证书（Full 模式，自动跳转 HTTPS） |

## 日常更新

改完本地 `index.html` 后：

```bash
cd github-pages
git add index.html
git commit -m "update MES page"
git push
```

推送后 1-2 分钟 GitHub Pages 自动更新。

## 数据说明（重要）

本页面原为 WorkBuddy 资料库 SmartPage 设计，依赖 `window.__SMART_PAGE__` SDK 连接云端资料表。

GitHub Pages 没有该 SDK，因此页面自动降级为**本机模式**：

- 数据存在浏览器 localStorage，只在本机有效
- 首次打开自动写入 5 条示例工单
- 工单增删改查、导入导出、字段显示设置在本机模式下可用
- **不跨设备同步**，换浏览器/清缓存后数据丢失

若需要多人共享、跨设备同步的数据，请使用 Cloudflare 版本：https://staryang.ccwu.cc （Pages + Functions + D1）。

## DNS 记录（Cloudflare）

| 类型 | 名称 | 值 | 代理 |
|---|---|---|---|
| A | @ | 185.199.108.153 | 已代理 |
| A | @ | 185.199.109.153 | 已代理 |
| A | @ | 185.199.110.153 | 已代理 |
| A | @ | 185.199.111.153 | 已代理 |

⚠️ 不要删除这些 A 记录，否则域名报 1016。
