# Tesserula 水墨标志的生成记录

水墨图形、宣纸主标和带墨纹的透明图形使用内置 `image_gen` 生成。以下保存各次使用的完整提示词。SVG 另以路径和渐变绘制，头像及其他透明底 PNG 由对应的 SVG 导出。

## 一、方寸山水

[宣纸底图形](../png/Tesserula-paper-mark.png) 沿用前期构图中的 T、六块山石与右上角的单独方块。

```text
Use case: logo-brand. Redesign the supplied Tesserula avatar in genuine Chinese 水墨写意 ink-wash style for a poetic independent game studio. This is a complete artistic reinterpretation of the paint and material. Preserve the visual identity of the supplied icon: its emphatic capital T, the wider slab foot, the few interlocking tesserae around it, the generous open seams and the single small tilted square that floats free at upper right. No words.
Paint on an uninterrupted field of warm, pale ivory Chinese xuan paper. Reverse the tones: the monumental T is intense black Chinese pine-soot ink, the grout is unpainted white paper. Build its broad lintel out of three bold ink shapes, a dark shaft and a flaring foot, all made with controlled, vigorous flat brush gestures. Allow authentic feibai 飞白 dry bristle streaks, subtle ink pooling and ragged broken edges, deep velvety blacks at the center, while keeping the silhouette designed, crisp and unmistakable at thumbnail size. Treat the few flanking mosaic stones as glimpses of a single, poetic black-and-white shanshui landscape: dark simple ink mountain silhouettes low down, one or two lighter overlapping peaks above, a narrow reserve of paper mist. Keep this landscape contained within the overall near-square tile silhouette and visually subordinate to the bold graphic black T. Air and silence, no tiny narrative details.
The only color is ONE bright cinnabar-red square chop-like brush dab, slightly tilted in the exact floating corner position of the former gold tile. This is a solid abstract red tile stamped with slight broken dry specks, no glyph on it. No second seal. Ink black, diluted cool ink grays, vermilion and paper only. An exquisite contemporary museum logo, an artist's seal with strong Japanese/Chinese ink graphic economy. Precise negative space and hand-painted character. The design has to function as a logo, not a full landscape illustration.
Composition: one centered emblem, front-facing, exactly square canvas. It should occupy about 64% of the canvas, slightly more breathing room around the red tile, safe inside a circular avatar crop. Empty surrounding paper, no scenic background. No typography besides the T, no Chinese characters, no border, no enso circle, no extra seals, no gold, teal or orange. Avoid watercolor splatter, noisy distress filters, digital bevels, drop shadows and mock-ups.
```

## 二、图文主标

[宣纸主标](../Tesserula.png) 以第一张水墨图形为主体，字形和排版沿用前期字标研究。

```text
Use case: logo-brand. Final stacked signature for the independent game label TESSERULA, a restrained Chinese sumi ink mark on lightly textured warm ivory xuan paper.
Image 1 is the approved black ink mountainous T emblem to reproduce exactly, including the position of its single vermilion square, irregular dry brush contours, the grid of six disconnected small ink mountain tiles on the two sides, the paper channels, the flared base of the bold black T, the ink textures and all tonal values. Center that exact symbol intact above ONE word.
Image 2 is a layout and lettering reference only. Adapt the beautiful Roman capitals in this reference (including the graceful descending R leg) into a precise, very slightly brushed dense black ink inscription on warm light uncoated paper, with balanced air between the letters. No colored type. Include exactly "TESSERULA" (T E S S E R U L A, nine capitals) in one line, same spelling. The word should feel finely hand-inked, refined and completely legible, with the subtle texture of well-printed book type. 
Composition of a finished identity: landscape 3:2 artboard. Center the combination optically on the canvas with plenty of plain empty xuan paper on all sides. Icon approximately 32 percent of total artboard width and the typography approximately 68 percent. Leave a deliberate gap beneath the foot of the emblem of about 0.7 of the capital-letter height. Match the paper dimensions and visual rhythm of a fine art publisher's colophon.
Only the mark and one word. Preserve the white unpainted paper background all around. No dark background, no other typesetting, no Chinese characters, no small print, no collateral, no extra seals, no caption, no mock-up, no clouds or mountains outside the mark, no frames, no decoration. The single tilted cinnabar red tile on the upper right of the symbol is the only color.
```

## 三、透明底水墨图形

[透明图形](../png/Tesserula-ink-transparent.png) 以第一张水墨图形为输入，启用透明背景。墨迹和雾气保留浅灰色，适合浅色背景。

```text
Use case: background-extraction. The input is the finished Tesserula painted logo icon. Extract the painted emblem with TRANSPARENT background as a production PNG. Remove all the physical cream-colored xuan paper, including the paper inside the seams between the stones and beneath the mist, letting it become genuinely transparent. Preserve the exact original mark, thicknesses, orientation, silhouette of each of the five ink-black T blocks and the six flanking blocks with miniature Chinese misty mountains and the one slightly tilted vermilion-red square upper right; preserve the relative placement, hand-brushed broken ink edges, the visible black ink and gray mountain wash. Make the light mist semitransparent, pure paper areas alpha zero. This is a faithful ink-only cutout to lay over other pale papers. Do not redesign or simplify the brushwork. No text, no backplate, no glow, no shadow, no halo, no checkerboard and no new elements. Square 1:1 file. Keep the original icon fully intact and centered, fitting the whole mark including its red corner in the central 70% of the canvas.
```

## 附录 · 水墨版之前的构图研究

这两轮用于确定图形和字母的比例。交付文件采用后续的水墨配色。

### 初始图形

```text
Use case: logo-brand. A single, beautiful, original graphic emblem for Tesserula, an artful indie game collective named after a tiny Roman mosaic stone. Make a production-ready square GitHub avatar, mark only.
Creative direction: an ancient mosaic that could be the emblem at the entrance to a tiny pixel world. An emphatic, unmistakable capital Roman T in warm luminous ivory limestone forms the central structure of a compact, almost square mosaic. Its wide lintel spans the top, a strong central stem with a subtle flare towards the foot. The T itself is built from just a handful of large hand-cut ivory tesserae. Nestle a few larger contrasting tiles of mineral peacock teal and fired terracotta on either side of its stem, like very abstract stepped terrain. Include a SINGLE signature detail: at the upper-right corner of the square one small sun-gold square tessera is slightly lifted and tilted from its place, a pixel coming to life, with a distinct gap of midnight blue. The eye reads the T first, the handmade mosaic and the escaping square second. Artistic restraint. A graphic designer's timeless and playful maker's stamp, with the sculptural presence of Roman capitals, the bold economy of a mid-century print and the grid logic of pixel art.
Construction: front-on 2D flat graphic, approximately 12 to 16 solid polygon tiles total; chunky, ever so slightly irregular clipped edges like hand-nipped stone, crisp clean contours. Generous, consistent deep ink grout channels between the shapes. Large masses of flat color. No details smaller than the grout. Palette of ivory, warm rust-red, saturated dark turquoise and one saffron-gold accent on solid deep midnight navy, edge-to-edge uniform flat background. No gradients, no texture noise, no 3D, no shading, no highlights, no shadows, no bevel.
Frame: one emblem centered optically on a 1:1 square canvas, fills about 66 percent of the canvas width and height with generous clear padding so it also works in a circular crop. No enclosing border, no circular plate, no square frame, no words, no typography beyond the emblematic T, no caption, no wordmark, no mock-up, no variants, no extra graphic elements, no watermark.
```

### 初始字标

```text
Use case: logo-brand. Design the official stacked logo lockup for the independent games label Tesserula. The supplied image is the approved symbol. Preserve the exact symbol design including the chunky cream capital T of irregular stone tiles, the 6 alternating turquoise and red stones either side of the central stem, its open grout channels, and the single individual small amber tile tilted above its upper right corner. Retain the shape and proportions and colors of every tile.
On the same uniform deep midnight navy background, center that one icon above the exact single line wordmark "TESSERULA" (9 letters T E S S E R U L A). The lettering is bespoke Roman stone-inscription capitals in warm ivory to match the T. Use confident medium-weight stems, subtle stroke contrast, fine carved wedge serifs, beautiful flowing S and confident elegant R leg, with spacious optically balanced tracking. The R and A are distinct. This should feel quietly artistic and contemporary, like a small publisher's emblem. Pure flat vector-style design, striking restraint and craftsmanship.
Landscape canvas 3:2. Place the complete mark and its name as one balanced, centered group, generous empty margins on all sides. The icon should span about 34 percent of the canvas width, and the wordmark about 66 percent. Deliberate space between the bottom of the icon and the top of the letters. Spell TESSERULA exactly. No other text. No mockup, no taglines, no other symbols, no side ornaments, no frame, no trademark signs, no shadows, no gradients, no photographic textures.
```


