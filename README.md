# christmas-tree-v17.6

一个纯前端、零依赖的 3D 粒子圣诞树网页（圣诞主题展示页）。

在线地址：https://user-0912-lgtm.github.io/christmas-tree/

## 效果

- 三条螺旋带组成的圆锥形粒子圣诞树，带呼吸浮动
- 树顶五角星旋转闪烁，彩色灯串明暗跳动
- 星空 + 飘雪 + 底部氛围光晕
- `Merry Christmas 2026` 渐变发光标题

## 交互

| 操作 | 效果 |
| --- | --- |
| 拖动鼠标 / 手指 | 旋转、俯仰视角（带惯性） |
| 点击画面 / 空格键 | 圣诞树 ⇄ 星云散开，平滑过渡 |

## 使用

直接用浏览器打开 `index.html` 即可，无需安装任何依赖，也没有外部 CDN 请求。

部署到 GitHub Pages 后，访问 `https://<用户名>.github.io/christmas-tree/` 就能在线查看。

## 兼容性

- 桌面 Chrome / Edge / Safari / Firefox 最新版
- 手机端自适应，支持触摸拖动

## 部署

仓库里包含 `.github/workflows/pages.yml`，推送到 `main` 后会自动构建并发布到 GitHub Pages。
