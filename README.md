# grand-luxury-tree-v17.6

网页版圣诞树（Grand Luxury Tree v17.6.5），由 GitHub 仓库 [Hwescon/christmas-tree-v17.6](https://github.com/Hwescon/christmas-tree-v17.6) 的单文件页面部署而来，通过 GitHub Pages 直接访问。

## 说明

- 单个 `index.html`，无需构建；Three.js、MediaPipe 从 CDN 加载
- 支持鼠标拖拽旋转、空格聚合 / Z 散开 / X 抓取照片等交互
- 手势控制需浏览器授权摄像头（MediaPipe Hands）
- 右侧「场景定制」可调祝福语、字体、颜色、粒子密度、雪量、背景音乐等

## 本地运行

直接双击 `index.html`。若摄像头或模型加载被浏览器策略拦截，用本地服务器打开更稳妥：

```bash
python3 -m http.server 8000
# 打开 http://localhost:8000
```

## 部署方式

GitHub Pages，分支 `main`，目录 `/ (root)`。

## 致谢

页面代码版权归原作者 Hwescon 所有，本仓库仅用于部署演示。
