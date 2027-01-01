# siYuanJun 工作台入口

https://siyuanjun.github.io/ —— 所有在线站点的总入口，3D 展位墙 + 可搜索清单。

## 维护规矩（防再乱）

- 站点清单唯一来源是 `sites.json`：新站点上线只往里面加一条，入口自动更新，不手改页面结构。
- 个人介绍只维护这一处；旧 `profile` 仓库已改为跳转回本页，不再单独维护。
- `showcase` 是子展厅（3D 工程作品展台），保留原仓库，在清单里作为「工程可视化」一站。
- GitHub profile README 只放本入口 + AI 解决方案库两个链接。

## 结构

- `index.html` 单文件页面（内联 CSS/JS，SVG 图标，无 emoji 图标）
- `sites.json` 站点清单：name / en / url / repo / cat / desc / tag
- 分类：主力产品 / 工程可视化 / 小应用
