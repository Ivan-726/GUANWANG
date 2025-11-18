# 麻将账本官网

这是麻将账本app的官方网站，用于微信开放平台审核。

## 部署方案

### 方案一：Vercel（推荐）

1. 注册 [Vercel](https://vercel.com) 账号（可用GitHub登录）
2. 点击 "Add New" -> "Project"
3. 导入此代码仓库或直接拖拽文件夹
4. 部署完成后会自动生成域名，格式：`https://your-project.vercel.app`

**优点：**
- 完全免费
- 自动HTTPS
- 全球CDN加速
- 部署简单快速

### 方案二：Netlify

1. 注册 [Netlify](https://netlify.com) 账号
2. 拖拽 `index.html` 文件到部署区域
3. 自动生成域名，格式：`https://your-site.netlify.app`

**优点：**
- 免费托管
- 拖拽即可部署
- 自动HTTPS

### 方案三：Gitee Pages（国内推荐）

1. 注册 [Gitee](https://gitee.com) 账号
2. 创建新仓库（可选公开或私有）
3. 上传 `index.html` 到仓库
4. 进入仓库 -> 服务 -> Gitee Pages
5. 点击"启动"即可生成网址：`https://your-username.gitee.io/repo-name`

**优点：**
- 国内访问速度快
- 支持中文
- 免费托管
- 操作简单

### 方案四：GitHub Pages

1. 创建GitHub仓库
2. 上传 `index.html` 到仓库
3. 在仓库设置中启用 GitHub Pages
4. 访问 `https://your-username.github.io/repo-name`

## 文件说明

- `index.html` - 官网主页
- `README.md` - 说明文档

## 微信开放平台审核

部署完成后，将生成的网址填写到微信开放平台的"官网地址"栏即可。

网站包含：
- ✅ 应用名称和介绍
- ✅ 功能说明
- ✅ 应用类型信息
- ✅ 联系方式
- ✅ 无需登录即可查看
