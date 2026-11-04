# GitHub Pages 发布说明

目标仓库：<https://github.com/SafeAI-Lab-X/embodied-safeworld>

启用后地址：<https://safeai-lab-x.github.io/embodied-safeworld/>

## 上传文件

把此目录的内容放到仓库 `main` 分支的根目录，确保 `index.html`、`styles.css`、`app.js`、`.nojekyll` 和 `assets/` 同级。不要把外层目录一并作为根目录上传。

网页优化版白皮书约 5.5 MB，保留全部 26 页及文字内容。建议通过 Git 推送完整目录。

在已登录且具有仓库写权限的电脑上，可先克隆目标仓库，将本目录内容复制到克隆目录，然后执行：

```sh
git add .
git commit -m "Add bilingual Embodied SafeWorld project website"
git push origin main
```

## 开启 Pages

由具有仓库管理权限的账号打开 **Settings → Pages**：

1. 在 **Build and deployment → Source** 选择 **Deploy from a branch**。
2. Branch 选择 **main**，目录选择 **/(root)**。
3. 点击 **Save**，等待部署完成。

这是无需编译的静态站点，`.nojekyll` 用于跳过 Jekyll。无需配置 Node.js、密钥或 GitHub Actions 工作流。

参考：[GitHub 官方发布源配置文档](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)。

## 本地预览与后续维护

在此目录运行：

```sh
python3 -m http.server 4173 --bind 127.0.0.1
```

打开 <http://127.0.0.1:4173/>。完成后按 `Ctrl+C` 关闭。

- `index.html`：页面结构与英文文案。
- `styles.css`：桌面和移动端样式。
- `app.js`：中文翻译、视频切换与白皮书结果图表。
- `assets/`：压缩后展示媒体、图标与原始白皮书。

英文为首次访问默认语言，后续访问保留访客上次选择。更换仓库名时，更新 HTML 中的 canonical / Open Graph 地址和 README 链接；页面资源使用相对路径。

代码正式发布后，可更新页面中的 **Code Coming Soon**，并添加真实的安装、使用及许可证信息。
