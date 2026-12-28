---
name: nnswing
description: 各種武器的揮舞軌跡與斬擊特效庫：依「劍／刀類、長柄類、重武器、軟兵類、遠程與奇門」五類整理揮舞動作、視覺軌跡形狀與英文提示詞，附特效修飾詞與 AI 影片補幀注意事項。使用者說「用 nnswing」「武器軌跡」「揮舞軌跡」「斬擊特效」時使用。
---

# nnswing：武器揮舞軌跡庫

給奇幻角色生圖與短影音用，搭配 `nnequipment`（武器種類）與 `nnreels` 使用，決定角色出招時空中的動態殘影與光軌形狀。

## 一、劍／刀類（長劍、武士刀、雙刀、巨劍）

| 編號 | 招式 | 軌跡形狀 | 英文提示詞 |
|---|---|---|---|
| 1 | 橫斬 | 水平展開的彎月弧線 | `horizontal sweeping slash arc` |
| 2 | 斜斬／袈裟斬 | 右上到左下或左上到右下的對角大弧 | `diagonal downward slash arc` |
| 3 | 上挑 | 由下往上的月牙弧 | `upward crescent slash` |
| 4 | 雙刀交叉斬 | X 字形兩道交叉光軌 | `cross-shaped X-slash trail` |
| 5 | 巨劍重劈 | 過頭大圓弧，尾端加厚並帶落地衝擊波 | `heavy overhead cleave arc with ground shockwave` |

## 二、長柄類（長槍、戟、關刀、棍）

| 編號 | 招式 | 軌跡形狀 | 英文提示詞 |
|---|---|---|---|
| 6 | 突刺 | 筆直銳利的直線殘影，前端帶螺旋氣流 | `straight piercing thrust trail with spiral wind` |
| 7 | 橫掃千軍 | 以身體為軸的 360 度大圓環光帶 | `wide 360-degree circular sweep ring` |
| 8 | 舞花／八字轉 | 連續的 ∞ 字形八字流光 | `continuous figure-eight spinning arc` |

## 三、重武器（戰錘、戰斧、連枷）

| 編號 | 招式 | 軌跡形狀 | 英文提示詞 |
|---|---|---|---|
| 9 | 過頭重砸 | 半圓往下壓，起手慢、落點最粗最亮 | `high overhead smash arc, thick heavy motion smear` |
| 10 | 迴旋甩擊 | 離心力拉出的螺旋狀大弧 | `centrifugal spiraling swing arc` |

## 四、軟兵類（九節鞭、流星錘、繩鏢）

| 編號 | 招式 | 軌跡形狀 | 英文提示詞 |
|---|---|---|---|
| 11 | 鞭擊 | S 形蛇行波浪長軌 | `serpentine S-curve whip trail` |
| 12 | 蓄力甩轉 | 高速旋轉的光輪 | `rapid spinning vortex ring` |
| 13 | 急甩急收 | 大弧甩出後直線彈射 | `wide arc snapping into a straight strike` |

## 五、遠程與奇門（弓箭、飛鏢、鐵扇）

| 編號 | 招式 | 軌跡形狀 | 英文提示詞 |
|---|---|---|---|
| 14 | 箭矢 | 微彎的拋物線細長光尾 | `sleek parabolic streak trail` |
| 15 | 暗器齊發 | 扇形散開的多條短直線 | `fan-shaped burst of sharp linear streaks` |
| 16 | 鐵扇 | 短促半月形氣流 | `short crescent wind-blade arc` |

## 六、軌跡特效修飾詞（可加在招式後面）

- **動態殘影（寫實風）**：`dynamic motion smear, crisp air distortion`
- **發光斬擊（動漫／奇幻風）**：`glowing slash trail, luminous crescent energy arc`
- **元素光軌**：依戰鬥服材質或屬性替換，例如 `fiery ember trail`（火）、`frost crystal mist trail`（冰）、`crackling lightning arc`（雷）、`jade green energy ribbon`（翡翠）
- **起手到收尾的層次**：`thick glowing core fading into wispy sparks at the tail`

## 七、做 AI 影片與補幀的提醒

- 揮舞動作太快、太亂容易讓補幀糊掉；要順暢的話，一次只做**單一大弧**（例如一記慢動作斜斬或一記橫掃），加上 `slow-motion single clean arc, no erratic flicker`。
- 出招瞬間可搭配 `nnediting` 的變速（揮出加快、命中瞬間放慢）和 `nnvoice` 的爆發衝擊感。
