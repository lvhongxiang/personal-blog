# Cloudflare Pages 部署说明

在 Cloudflare Pages 中连接这个项目所在的 Git 仓库后，使用下面的构建设置：

- Framework preset: `Astro`
- Build command: `npm run build`
- Build output directory: `dist`
- Root directory: `personal-blog`
- Node.js version: `20` 或更新版本

如果要使用自己的域名，在 Pages 项目里进入 `Custom domains`，添加你已经绑定到 Cloudflare 的域名即可。

上线前建议把 `astro.config.mjs` 里的 `site` 改成你的正式域名，例如：

```js
site: "https://your-domain.com"
```
