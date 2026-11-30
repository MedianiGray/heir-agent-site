# 继承者 HeirAgent · 在线文档

这个仓库只放**生成的静态站点**，不放源码。内容是主仓库（私有）里 Markdown 文档的阅读版，
由 `deploy/scripts/build-site.py` 生成，通过 GitHub Pages 托管。

## 在线地址

https://medianigray.github.io/heir-agent-site/

发布方式：Settings → Pages → Deploy from a branch → `main` / `(root)`（纯静态 HTML，不走 Jekyll，靠 `.nojekyll` 保证原样输出）。

## 门面细节（v0.11 起，回归时逐项验）

- 每页独立 `description` 与 `og:title/description/url/image`：转发到微信/飞书/QQ 有卡片，不是一行裸标题
- `robots.txt` + `sitemap.xml`（从站点清单生成，`lastmod` 取源文件最后一次提交日期）
- 自建 `404.html`（三个出口、带 `noindex`），错链不再落到 GitHub 默认页
- 单 `<nav>` + `aria-current`、跳到正文的 skip link、`focus-visible` 焦点框（键盘可用）
- 页内目录（H2 ≥3 自动生成）、标题锚点、表格横滚包裹、`@media print`（打印只剩正文）
- 侧栏标题筛选；手机端目录收成折叠抽屉
- 分享图 `share.png`（1200×630）与 `share-300.png`（300×300，微信 32KB 限制内）

## 收录了什么

| 分组 | 页面 |
|---|---|
| 总览 | 概览、变更记录 |
| 起步 | 五层蓝图、落地路线图 |
| 运行 | 多岗位路由、运行规则、工具边界、心跳清单 |
| 传承 | 交接手册母版、学委交接手册、宣传交接手册、宣传排版校验题、验收包、首次起服验收表、L5 提炼演练题 |
| 岗位 | 学委任务卡（T1–T10）、宣传任务卡（T1–T6）、技能库（8 个） |
| 演进 | 多智能体（配置与授权矩阵）、模板复用体检、自我进化 L5 |
| 部署 | 部署指南、PVE 一键部署、起服清单、云端验证 |

## 刻意不收录

- 个人档案（`USER.md`）、身份卡、岗位实况记录：含个人身份与真实名单
- 验收包的**参考答案**：要拿去测人，答案一公开，题就作废
- `.env` 与任何密钥

构建脚本里有一条禁词扫描，命中"真实姓名 / 个人邮箱 / 岗位实况 / 真实密钥样式"就直接中止构建，
不是靠人记得别发包。

## 为什么单独一个仓库

主仓库是 Private（里面有个人信息与真实素材）。GitHub Pages 对私有仓库要付费方案，
所以拆出这个只含可公开文档的 Public 仓库：隐私留在私有侧，阅读版对外。

## 怎么更新

在主仓库跑一条命令即可（构建 → 提交 → 推送）：

```bash
bash deploy/scripts/publish-site.sh -m "sync: 文档更新"          # Linux / 云主机
powershell -File deploy/scripts/publish-site.ps1 -Message "sync: 文档更新"   # Windows
```

不要直接改这里的 HTML —— 下次构建会覆盖。
