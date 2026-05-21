# 童装 AI 穿版网页版

这是整理好的纯网页上传包。

## 文件说明

- `index.html`：网页入口
- `config.js`：后端 API 地址配置

## 本地预览

本地后端启动后，直接打开：

```text
index.html
```

或用本地静态服务打开也可以。

## 上传到 GitHub / Netlify / Vercel

上传整个 `kids-tryon-web-upload` 文件夹里的所有文件。

上线前需要先把 `config.js` 里的地址改成你的线上后端 HTTPS 地址：

```js
window.KIDS_TRYON_API = 'https://你的后端域名';
```

注意：GitHub Pages 只能托管前端静态网页，不能运行 Python 后端。你的 `server.py` 需要单独部署到服务器，或者继续使用临时隧道地址。
