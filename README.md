# 连连看 Lianliankan

一个用纯 HTML / CSS / JS 实现的连连看小游戏，支持电脑（鼠标）和手机（触屏）。
单文件实现，零依赖，开箱即玩。

## 玩法

- 点击一张牌选中，再点击另一张相同的牌，若两张之间可以用 **不超过两个拐弯** 的路径连通（路径中不能穿过其他未消除的牌，但可以走到棋盘外），就会被消除。
- 消除所有牌即获胜，左上角显示计时与剩余对数。
- 顶部按钮：
  - **难度**：简单 6×8 / 普通 8×10 / 困难 10×12
  - **💡 提示**：高亮一对可消除的牌
  - **🔀 重排**：打乱剩下的牌（保证至少有一对可消）
  - **🔄 重开**：开始新一局
- 当场上没有可消的对时会自动重排。

## 本地运行

直接双击 `index.html` 用浏览器打开即可。

## 部署到 GitHub Pages

1. 在 GitHub 新建一个仓库，例如 `lianliankan`。
2. 把本目录里的 `index.html`（和这份 README）推送到仓库的 `main` 分支根目录：

   ```bash
   git init
   git add index.html README.md
   git commit -m "init: lianliankan game"
   git branch -M main
   git remote add origin https://github.com/<你的用户名>/lianliankan.git
   git push -u origin main
   ```

3. 打开仓库 → **Settings** → **Pages**。
4. **Source** 选 `Deploy from a branch`，**Branch** 选 `main` / `/ (root)`，保存。
5. 等待几十秒，刷新 Pages 页面会显示访问链接：
   `https://<你的用户名>.github.io/lianliankan/`
6. 手机扫开同一链接即可游玩。

> 想用自定义域名，可在 Pages 设置里填 Custom domain。
