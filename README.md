# christmas-tree-v17.6

单文件圣诞树动画页，纯 Canvas 绘制，无任何外部依赖，可直接放到 GitHub Pages。

## 直接打开

双击 `index.html`，或拖进浏览器即可。

## 交互

- 自动旋转的三维粒子圣诞树，彩灯沿螺旋缠绕并呼吸闪烁
- 全屏飘雪 + 星空 + 树下积雪
- 点击 / 轻触画面，会从点击处散出金色火花许愿
- 自适应手机与桌面，竖屏横屏都居中

## 部署到 GitHub Pages

1. 在 GitHub 新建仓库，例如 `christmas-tree-v17.6`（Public）
2. 把 `index.html` 上传到仓库根目录
3. 仓库 → Settings → Pages → Source 选 `Deploy from a branch`，分支 `main`、目录 `/ (root)`，保存
4. 等 1 分钟左右，访问 `https://<你的用户名>.github.io/christmas-tree-v17.6/`

本地用命令行推送也可以：

```bash
git init
git add index.html
git commit -m "christmas tree v17.6"
git branch -M main
git remote add origin https://github.com/<你的用户名>/christmas-tree-v17.6.git
git push -u origin main
```

## 自定义

打开 `index.html`，脚本开头几个常量即可调：

| 常量 | 作用 |
| --- | --- |
| `R0` | 树的宽度比例（越大越胖） |
| `TURNS` | 彩灯缠绕圈数 |
| `LIGHT_RGB` | 彩灯配色数组 |
| `n = 2600` | 枝叶粒子密度，低端设备可调小 |
| `.caption h1` | 标题文字与配色 |

标题文案、年份都在 HTML 里直接改。