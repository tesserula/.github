# Tesserula · 方寸山水

![Tesserula 水墨主标](./Tesserula.png)

五块浓墨拼成 **T**，两侧的六块山石从远到近，留白连成云雾。右上角的一方朱印，也是跳出网格的一颗像素。

## 选用文件

| 用途 | PNG | 可编辑 SVG |
| --- | --- | --- |
| GitHub 组织头像 | [头像，1024 × 1024](./Tesserula-avatar.png) | [头像](./svg/Tesserula-avatar.svg) |
| 宣纸主标 | [图文，1536 × 1024](./Tesserula.png) · [图形，1254 × 1254](./png/Tesserula-paper-mark.png) | — |
| 浅色背景上的水墨图形 | [带墨纹的透明图形](./png/Tesserula-ink-transparent.png) | — |
| 透明底独立图形 | [图形](./png/Tesserula-mark.png) | [图形](./svg/Tesserula-mark.svg) |
| 透明底上下组合 | [主标](./png/Tesserula-stacked.png) | [主标](./svg/Tesserula.svg) |
| 浅底横版 | [墨色](./png/Tesserula-horizontal.png) | [墨色](./svg/Tesserula-horizontal.svg) |
| 深底横版 | [米白](./png/Tesserula-horizontal-on-dark.png) | [米白](./svg/Tesserula-horizontal-on-dark.svg) |

头像版加宽了石片之间的缝隙，四周为圆形裁切留出了空间。宣纸主标保留了纸纹与墨色变化。带墨纹的透明图形在白色或米色底上效果最好。

矢量版以路径和渐变重画，简化了纸纹和飞白。可分别编辑山景 `mountains`、墨字 `black-t`、朱印 `vermilion` 和字标 `tesserula-wordmark`。字母均为独立路径，无需安装字体。

## 放进 GitHub README

将两个横版 SVG 放到 README 同级的 `svg/` 文件夹中，复制下方代码即可根据浏览器的深浅色偏好显示对应字色。

```html
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./svg/Tesserula-horizontal-on-dark.svg">
  <img src="./svg/Tesserula-horizontal.svg" alt="Tesserula" width="400">
</picture>
```

[查看水墨原图的生成说明与完整提示词](./source/prompts.md)

