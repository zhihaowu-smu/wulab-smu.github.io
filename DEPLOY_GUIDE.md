# Wu Lab 网站免费部署指南

本压缩包内含完整的静态网站与 AI 可读性配套文件：
- `index.html`：实验室主网页（含 Schema.org JSON-LD 结构化数据）
- `llms.txt`：面向大语言模型的实验室核心摘要索引
- `robots.txt`：允许主流搜索引擎与 AI 爬虫索引
- `sitemap.xml`：站点地图

## 方案 A：GitHub Pages（最推荐，零成本 + 完整 AI 优化）
1. 在 GitHub 新建一个公开仓库，命名为 `wulab-smu.github.io`（或使用现有账号名 `<username>.github.io`）。
2. 将本压缩包内的所有文件上传到仓库根目录并提交（Commit）。
3. 进入仓库 **Settings -> Pages**，Source 选择 `Deploy from a branch`，Branch 选择 `main` / `/ (root)` 并保存。
4. 1–2 分钟后即可通过 `https://wulab-smu.github.io` 访问，并可在 SMU 院系个人主页添加该网址链接。

## 方案 B：SMU `s2.smu.edu` Linux 空间（使用 `smu.edu` 域名）
1. 通过 SMU OIT（`help@smu.edu` 或 `smu.edu/help`）申请开通 `s2.smu.edu` 科研静态网页空间。
2. 使用 SFTP 将本压缩包内的全部文件上传至分配的 `public_html` 目录即可生效。
