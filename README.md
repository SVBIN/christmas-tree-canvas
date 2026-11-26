# Christmas Tree Canvas Animations

两个纯前端、零依赖的圣诞树动画，单文件 HTML + Canvas 2D，双击即可运行。

- `christmas_tree_cycle.html` —— 粒子圣诞树 + 六套配色轮转，背景滚动显示自身源码
- `realistic_tree.html` —— 写实向分层圣诞树场景，含极光、月亮、灯笼、鹿、雪雾与诗句

## 快速开始

不需要安装任何东西，不需要联网。

1. 下载任意一个 `.html` 文件
2. 右键 → 打开方式 → Chrome / Edge
   （直接双击如果进了记事本，就按上面说的改）
3. 建议在电脑上看，手机可能掉帧

## 两个 Demo 的差别

| | christmas_tree_cycle | realistic_tree |
|---|---|---|
| 画风 | 粒子、抽象 | 写实、层次 |
| 树的实现 | 数千粒子按桶归类渲染 | 分层裁剪 + 预烘焙枝条，逐枝画松针 |
| 氛围 | 星空、流星、烟花 | 极光、月亮光晕、地雾、雪、浮尘 |
| 装饰 | 灯笼、彩球 | 灯串、挂球、灯笼、鹿剪影 |
| 文字 | Merry Christmas + 侧边祝福 | 诗句碎片 + 祝福语 |
| 特色 | 6 套配色自动轮转；背景是自身的源码 | 分层伪 3D，画面更“厚” |

## 技术说明

- 单文件自包含：无 CDN、无外部图片、无字体文件、无网络请求
- Canvas 2D 绘制，`requestAnimationFrame` 驱动
- 所有随机数带固定种子，同一时刻的画面可复现
- 文字使用系统字体（Brush Script MT / Microsoft YaHei），Windows 上效果最完整

## 想改成自己的

打开 HTML，从文件开头的常量改起：

- **christmas_tree_cycle**：`THEMES` 数组（配色）、`ORDER`（切换顺序）、`HOLD` / `FADE`（每套停留与过渡时长）
- **realistic_tree**：`buildTiers`（树的分层比例）、各 `draw*` 函数里的颜色与数量参数

改完直接刷新浏览器看效果，不需要构建。

## License / 许可

本项目采用 **CC BY-NC 4.0（署名 — 非商业性使用）**，详见 [LICENSE](LICENSE)。

- ✅ 可以：自由复制、修改、二次创作、分享
- ✅ 但必须：注明出处（署名本仓库），并说明是否改动
- ❌ **不可以商用**：不得售卖、不得用于付费产品/服务、不得用于广告或商业推广

如需商业授权，请开 Issue 联系作者单独协商。
