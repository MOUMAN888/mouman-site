# 个人网站

这是一个静态个人网站的源代码，主要用于展示简历、项目、经历和技术栈等内容。网站使用纯 HTML + Tailwind CSS 构建，适合作为毕业求职或个人作品展示页面。

在线预览: [https://blog.mouman.top](https://blog.mouman.top)


---

## 🛠 技术栈

- 纯静态 HTML
- [Tailwind CSS](https://tailwindcss.com/)（通过 CDN 引入）
- Google Fonts (Inter、JetBrains Mono)
- 少量自定义 CSS 和 JavaScript，用于滚动动画、进度条、打字机效果等

> 不需要构建工具或依赖，打开 `index.html` 即可预览。

---

## 🧱 项目结构

```
personal_website/
├── index.html         # 主页面
├── assets/            # 静态资源目录
│   └── resume.pdf     # 简历 PDF 文件（可下载）
└── README.md          # 项目说明文档
```

---

## 🚧 本地预览

1. 克隆或下载仓库到本地。
2. 使用浏览器直接打开 `index.html`。
3. 如果需要在本地服务器上预览，可以使用任何静态服务器，例如：
   ```bash
   # 使用 Python 3 内置服务器
   cd personal_website
   python -m http.server 8000
   ```
4. 打开 `http://localhost:8000/`，即可查看页面。

> 🚀 你也可以直接访问在线预览： [https://blog.mouman.top](https://blog.mouman.top)

---

## ✍️ 修改与扩展

- 直接编辑 `index.html` 中的内容，更新个人信息、项目或经历。
- 样式使用 Tailwind CSS，修改类名或添加自定义 `<style>` 即可。
- 如果需要使用构建流程（例如 PostCSS、压缩），可自行引入工具链。

---

## 📄 许可证

本项目按照 MIT 许可证开源，欢迎自由使用和修改。

---

## 📬 联系方式

- GitHub: [https://github.com/MOUMAN888](https://github.com/MOUMAN888)
- 博客: [https://blog.csdn.net/m0_74472154](https://blog.csdn.net/m0_74472154)

欢迎交流与反馈！
