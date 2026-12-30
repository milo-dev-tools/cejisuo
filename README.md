# 测机所 cejisuo.com

中立的服务器实测站。Hugo + Blowfish 主题，GitHub Pages 托管。

## 发文
在 `content/reviews/` 新建 Markdown，frontmatter 参考现有示例（score/verdict/plan/specs/price 等），正文按固定结构：30 秒结论 → 硬件双工具交叉验证 → 网络 → 流媒体/AI 解锁 → IP 质量多源并列 → 稳定性 → 原始数据与更新记录。没实测写「未测」。

## 本地预览
需要 Hugo extended >= 0.169：
```
hugo server
```
## 部署
push 到 main 后 GitHub Actions 自动构建部署 GitHub Pages（`.github/workflows/pages.yml`）。域名 cejisuo.com 注册并配 DNS 后：把 config/_default/hugo.toml 的 baseURL 改回 https://cejisuo.com/，在仓库 Settings > Pages 填自定义域名并开 Enforce HTTPS。
