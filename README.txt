# QuantTrade V3.0 iPhone 免费模拟版

## 文件
- `index.html`：单页模拟交易应用
- `manifest.json`：PWA 安装信息
- `sw.js`：静态资源离线缓存

## GitHub Pages 部署
1. 在 GitHub 创建一个 **Public** repository，例如 `quanttrade-pwa`。
2. 在仓库页面选择 Add file -> Upload files。
3. 将本文件夹内的三个文件上传到仓库根目录（不是上传 ZIP 压缩包）。
4. Commit changes。
5. 打开仓库 Settings -> Pages。
6. Build and deployment 选择 Deploy from a branch；Branch 选择 `main`，目录选择 `/ (root)`，保存。
7. 等待 GitHub Pages 发布，网址通常为 `https://你的用户名.github.io/quanttrade-pwa/`。

## 限制
这是纯前端演示版，行情使用 OKX 公共 REST API。模拟资金/持仓/记录保存在浏览器 localStorage。没有真实交易、私有 API、云端数据库或后台进程。不能保证 iPhone 关闭页面后持续运行。请先仅用于模拟学习。
