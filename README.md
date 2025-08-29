# 武汉微振科技有限公司 官网

本项目为 **武汉微振科技有限公司** 的静态单页网站，适用于 GitHub Pages / Netlify / Vercel 等平台部署。

## 目录结构
- `index.html` — 主站点页面
- `README.md` — 项目说明文件

## 部署方式

### GitHub Pages
1. 新建仓库，将本目录推送到仓库根目录。
2. 打开仓库 Settings → Pages，选择 `main` 分支的根目录。
3. 保存后等待几分钟，即可通过 GitHub Pages 分配的 URL 访问。

### Netlify
1. 登录 [Netlify](https://app.netlify.com/)，选择 **Import an existing project**。
2. 连接 GitHub 仓库或直接拖拽整个目录上传。
3. 系统自动构建并分配访问域名。

### Vercel
1. 登录 [Vercel](https://vercel.com/)，新建项目。
2. 导入 GitHub 仓库或上传文件夹。
3. 一键部署，自动获得访问地址。

---

> 如需进一步扩展（多页面、静态资源、样式拆分），可在本目录下创建 `assets/` 子目录，放置 JS / CSS / 图片文件，并在 `index.html` 中引用。
