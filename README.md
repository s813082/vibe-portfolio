# vibe-portfolio

Barry's side project 集散地 — 一個純 HTML/CSS/JS 的 GitHub Pages portfolio。

## 新增專案

編輯 `projects.json`，加一筆：

```json
{
  "name": "my-project",
  "description": "一句話描述",
  "tags": ["Tag1", "Tag2"],
  "github": "https://github.com/s813082/my-project",
  "emoji": "🚀"
}
```

Commit & push，完成。

## 本機預覽

```bash
cd vibe-portfolio
python3 -m http.server 8080
# open http://localhost:8080
```

## 部署

GitHub Pages → Settings → Pages → Deploy from branch `main`, folder `/ (root)`。
