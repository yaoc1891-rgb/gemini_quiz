# GitHub 静态刷题网页使用说明（已针对 iPhone Safari 触摸交互优化）

这是一个专为 **GitHub Pages** 设计的纯前端单页刷题应用，支持 **单选题、多选题、填空题、看图判断题**，无需后端服务器即可运行。

## 文件结构说明
- `index.html`：刷题系统主程序（包含全部界面与刷题逻辑，已修复 iOS Safari 点击延迟与文件上传兼容问题）。
- `questions.json`：示例题库文件（支持多套试卷，网页打开时会自动检测并提示同步）。
- `images/`：存放看图判断题的本地配图文件夹（在 JSON 的 `image` 字段填 `"images/xxx.png"` 即可）。

## 部署到 GitHub Pages 步骤
1. 在 GitHub 上新建一个仓库（Public 或 Private 均可）。
2. 将压缩包解压后的 `index.html`、`questions.json`（以及您自己的 `images/` 文件夹）上传到仓库根目录。
3. 进入仓库的 **Settings -> Pages**，在 **Build and deployment -> Branch** 下选择 `main` 分支和 `/ (root)` 目录，点击 **Save**。
4. 等待约 1 分钟，在 iPhone Safari 打开 `https://你的用户名.github.io/仓库名/` 即可流畅刷题。
