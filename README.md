# Scientific Calculator Support Site

这是科学计算器的隐私协议与技术支持静态站点，包含中文、英文、日语、法语、西班牙语、葡萄牙语、阿拉伯语、韩语和俄语。阿拉伯语页面会自动切换为从右到左排版。

## 页面入口

- `index.html` 提供站点首页
- `privacy.html` 是可填写到 App Store Connect 的隐私政策网址
- `support.html` 是可填写到 App Store Connect 的技术支持网址
- 通过 `?lang=zh-Hans`、`?lang=en`、`?lang=ja`、`?lang=fr`、`?lang=es`、`?lang=pt`、`?lang=ar`、`?lang=ko` 或 `?lang=ru` 分享指定语言页面

## GitHub Pages 部署

该目录可以作为独立仓库根目录发布。创建空仓库后，在本目录执行以下命令：

```bash
git init
git add .
git commit -m "Create multilingual privacy and support site"
git branch -M main
git remote add origin https://github.com/<your-account>/<your-repository>.git
git push -u origin main
```

在仓库设置的 Pages 选项中，将 Source 设为 `Deploy from a branch`，Branch 选择 `main`，目录选择 `/ (root)`。发布完成后，隐私政策和技术支持地址分别为仓库 Pages 域名下的 `/privacy.html` 和 `/support.html`。仓库中保留了 `.github/workflows/pages.yml`，如果以后为 GitHub 令牌开启 `workflow` 权限，也可以切换到 GitHub Actions 发布。

## 内容说明

当前隐私协议依据 iOS 项目现状编写，描述离线计算、本地保存、无账户和无第三方分析等行为。若应用未来加入联网、账号、广告或分析功能，应在发布前同步更新协议和 App Store Connect 隐私问卷。
