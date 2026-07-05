# 公司官网 Cloudflare Pages 模板

这是一个零依赖静态官网，可以直接部署到 Cloudflare Pages。

## 本地预览

直接在浏览器打开 `index.html` 即可预览。如果想使用本地服务器：

```bash
python3 -m http.server 8788
```

然后访问 `http://localhost:8788`。

## Cloudflare Pages 部署

1. 将这些文件推送到 GitHub 仓库。
2. 在 Cloudflare Dashboard 进入 `Workers & Pages`。
3. 选择 `Create application` -> `Pages` -> `Connect to Git`。
4. 选择你的仓库。
5. 构建设置：
   - Framework preset: `None`
   - Build command: 留空
   - Build output directory: `/`
6. 部署完成后，在项目的 `Custom domains` 中添加你的域名。

## 上线前需要替换

- `index.html` 中的 `公司名称`
- 页面标题、服务介绍、案例内容
- `hello@example.com`
- 表单如果要真正收信，需要接入第三方表单服务、Cloudflare Pages Functions，或改成 mailto/企业微信等方式。
