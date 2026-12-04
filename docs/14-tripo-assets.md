# 3Dモデルを Tripo で作る(作るものの優先順位と、渡すプロンプト)

Claude(このプロジェクトのコード)は、**配置・大きさ・動き**を受け持ち、**見た目(3Dモデル)は Tripo** で作る。
ここには、作るものの優先順位と、Tripo に渡す文章(プロンプト)をまとめる。

## 分担の考え方

- **Tripo は、1つの物(建物1棟・家具1つ)を作る道具。** 村全体を、1つのモデルとして作ってもらうのではない。村の並び(道・区画・広場)は、コードの配置のまま。それぞれの建物・物を、Tripo のモデルに差し替える。
- 地面(芝生・道・広場の石畳)は、Tripo ではなく、コードの平面に、画像(テクスチャ)を貼る。
- 村人(人の体)は、動き(歩く・座る)の仕組みが要るので、**最後**にする(髪型・服・顔の付け替えも、いまの仕組みと合わせる必要がある)。

## 差し替えの手順(読み込みの仕組みは、できている)

1. Tripo でモデルを作り、**GLB 形式**で書き出す。
2. `game/public/models/` に、下の表の**ファイル名**で置く(例: `game/public/models/apartment.glb`)。
3. ゲームを開き直すと、**置いた物だけ**、いまの簡易な形の代わりに、そのモデルが出る(置いていない物は、いまの形のまま)。読み込めると、画面に「3Dモデルを N種類 読み込んだ」と出る。

ゲーム側が、自動で合わせること:

- **大きさ**: モデルの大きさによらず、表の「ゲームでの大きさ」の箱に、縦横比を保って収める。
- **位置**: モデルの底の中心を、地面の上の、建物の中心に合わせる(モデルの原点がずれていても、直す)。
- **向き**: モデルの正面(入口)が **+z**(Tripo で「正面からカメラを見ている」向き)だと考える。向きが違うときは、`game/public/models/manifest.json` で回す:
```json
{
  "apartment": { "rotY": 90 },
  "house_small": { "file": "my_cabin_v2.glb", "scale": 1.1, "y": 0 }
}
```
  `rotY`(度): 向きの補正 / `file`: ファイル名が表と違うとき / `scale`: 大きさの補正(箱に収めたあとに掛ける) / `y`(m): 高さの補正。

入れ替えたあとも、ゲームの仕組みは変わらない:

- **家の中に入ると**、その建物だけ、モデルを隠して、いまの中の形(壁・床・家具)に戻す(外から作ったモデルは、中がないことが多いため)。アパート・会社のビル・お店・自分の家が、そうなる。
- **自分の家**のモデルは、**高さで壁と屋根の色を塗り分ける**(壁の高さより下が壁の色、上が屋根の色)。白い壁・薄い灰色の屋根で作ると、大工小屋で選んだ色が、そのまま出る。
- **看板の文字**(「床屋」「アパート1」など)は、ゲームの板を残す(モデルの前に出る)。
- **木**(`tree_1〜3`)は、森の400本に、順番に割り当てる。**柵**(`fence`)は、牧場の柵に、2 m ごとに並べる。**街灯**(`street_lamp`)は、モデルを置いたときだけ、大通りに立つ。
- **動物**(`cow`・`sheep`・`chicken`)、**落ちているもの・手に持つもの・投げたもの**(`food_*`・`trash`・`medicine`・`parcel`)、**置いた家具**(`f_*`)も、モデルがあれば、モデルになる。

確認用:

- **モデルの確認ページ**: 開発用のサーバーを動かして、`http://localhost:5173/viewer.html?key=apartment` を開くと、そのモデルを、**正面(+z)・右・後ろ・左の4方向**から見られる。ゲームと同じ大きさ合わせをして、人(1.7 m の赤い柱)と並べ、正面の向きに黄色の矢印を出す。下に、ゲームでの大きさと三角形の数が出る。**入口が「正面」の絵に写っていれば、向きは合っている**(写っていなければ、manifest の `rotY` で回す)。
- `npm run make-test-models` で、確認用の簡単なモデル(箱の組み合わせ。正面に黄色の印)を、`game/public/models-test/` に作る。`?models=models-test` を付けて開くと、それを読み込む。
- `npm run model-check`: 読み込み・大きさ合わせ・入れ替え・建物の中での切り替えの検査(9件)。

## 全部に共通で付ける言葉(画風をそろえる)

どのプロンプトの最後にも、次を付ける(画風・色合いを、そろえるため)。

```
stylized low-poly game asset, soft pastel colors, clean simple shapes, Japanese countryside town, cozy, single object, centered, no ground plane, no background, front view facing camera
```

Tripo の設定:

- **Text to 3D**(文章から)。うまくいかないものは、絵(画像生成AIで描いた絵・自分で描いた絵)を用意して **Image to 3D** にする。
- 低ポリゴンの設定(Smart Low-Poly など)があれば、使う。書き出しは **GLB**。
- 建物は、**左右対称・正面がはっきりした**ものが扱いやすい。

## 優先順位

いちばん目に入るもの・数が多いものから。

### 優先度 1: 住まいと、毎日行く建物(画面の大部分を占める)

| # | 物 | ファイル名 | ゲームでの大きさ(幅×奥行き×高さ m) | 数 |
| --- | --- | --- | --- | --- |
| 1 | アパート(団地) | `apartment.glb` | 8 × 8 × 8.5(3階建て) | 5棟(村人50人) |
| 2 | 小さな小屋 | `house_small.glb` | 4 × 4 × 3.8 | 建てた数 |
| 3 | 普通の家 | `house_normal.glb` | 6 × 6 × 4.7 | 建てた数 |
| 4 | 立派な家 | `house_large.glb` | 9 × 7.6 × 7.9(2階建て) | 建てた数 |
| 5 | コンビニ | `store.glb` | 7 × 5 × 3.8 | 1 |
| 6 | 会社のビル | `office.glb` | 8 × 8 × 9.5(3階建て) | 3 |

家は、**大工小屋で壁と屋根の色を変えられる**。そのため、家のモデルは、**白い壁・薄い灰色の屋根**で作ってもらい、色はゲームで付ける(壁と屋根の境目の高さで、色を分ける)。

### 優先度 2: 商店街・公共の建物

| # | 物 | ファイル名 | 大きさ(m) |
| --- | --- | --- | --- |
| 7 | 床屋 | `shop_barber.glb` | 5.6(正面の幅)× 4.6 × 4.9 |
| 8 | 服屋 | `shop_clothes.glb` | 同上 |
| 9 | 家具屋 | `shop_furniture.glb` | 同上 |
| 10 | 薬屋 | `shop_pharmacy.glb` | 同上 |
| 11 | 飲食店 | `shop_restaurant.glb` | 同上 |
| 12 | 質屋 | `shop_pawn.glb` | 同上 |
| 13 | 交番 | `koban.glb` | 5 × 4 × 3.8 |
| 14 | 大工小屋 | `carpenter_shed.glb` | 8 × 6 × 4.9 |
| 15 | 商店街の入口のアーチ | `arch.glb` | 7.2 × 0.4 × 4.6 |

お店の看板の文字(「床屋」など)は、Tripo では崩れやすい。**看板は、文字のない板**にしてもらい、文字はゲームで貼る。

### 優先度 3: 牧場・広場・公園・道ばた(村らしさ)

| # | 物 | ファイル名 | 大きさ(m) |
| --- | --- | --- | --- |
| 16 | 家畜小屋 | `barn.glb` | 9 × 6 × 6.8 |
| 17 | 牛 | `cow.glb` | 1.6(長さ)× 0.85 × 1.4 |
| 18 | 羊 | `sheep.glb` | 1.0 × 0.65 × 0.9 |
| 19 | 鶏 | `chicken.glb` | 0.45 × 0.3 × 0.5 |
| 20 | 木の柵(2 m 分) | `fence.glb` | 2 × 0.2 × 1.3 |
| 21 | 干し草のロール | `hay.glb` | 1.4 × 1 × 0.9 |
| 22 | 井戸 | `well.glb` | 直径 2 × 高さ 2 |
| 23 | 木(3種) | `tree_1〜3.glb` | 高さ 4〜7 |
| 24 | ベンチ | `bench.glb` | 1.6 × 0.5 × 0.8 |
| 25 | ゴミ箱 | `trash_bin.glb` | 0.7 × 0.7 × 0.8 |
| 26 | 街灯 | `street_lamp.glb` | 高さ 3.5 |

### 優先度 4: 持ち物・家具(手に持つ・家の中)

| # | 物 | ファイル名 |
| --- | --- | --- |
| 27 | おにぎり・お菓子の袋・カップ麺・サンドイッチ・お弁当 | `food_onigiri.glb` など |
| 28 | 丸めた紙くず(ゴミ)・薬の箱・段ボール箱 | `trash.glb`・`medicine.glb`・`parcel.glb` |
| 29 | いす・観葉植物・スタンドライト・ローテーブル・じゅうたん・本棚・ソファ・テレビ・ベッド | `f_chair.glb` など |

### 優先度 5: 村人(体・動き)

| # | 物 | メモ |
| --- | --- | --- |
| 30 | 村人の体(男女・子どもなど) | 歩く・座る・殴るなどの動き(リグ)が要る。いまの顔・髪型・服の付け替えの仕組みと合わせる必要があり、いちばん手間がかかる。ほかが終わってから考える |

## プロンプト(英語。共通の言葉は、最後に付ける)

### 優先度 1

1. **アパート**
```
three-story Japanese apartment building, cream plaster walls, flat roof with railing, a row of balconies with laundry rails on each floor, one entrance door with a small canopy at the center of the front, square footprint, mailboxes beside the door
```
2. **小さな小屋**
```
tiny one-room wooden cabin, plain white walls, light gray pyramid roof, one small front door at the center, one small window on each side, simple stone step, square footprint
```
3. **普通の家**
```
small two-bedroom family house, plain white walls, light gray gable roof, front door at the center with a small porch light, two windows on the front, square footprint, single story
```
4. **立派な家**
```
large two-story family house, plain white walls, light gray hip roof, chimney, covered front porch with two wooden pillars, front door at the center, two rows of windows, rectangular footprint
```
5. **コンビニ**
```
small Japanese convenience store, white walls, large glass front with automatic sliding door at the center, green and orange stripes along the top of the building, blank sign board above the entrance, flat roof
```
6. **会社のビル**
```
small three-story office building, gray concrete and blue glass windows in a regular grid, glass entrance door at the center of the front, flat roof with a small rooftop unit, blank sign plate beside the door, square footprint
```

### 優先度 2

7. **床屋**
```
small barber shop, light gray walls, blue and white striped awning over the front, glass door at the center, two display windows, a red white and blue spinning barber pole beside the door, blank sign board on the roof edge, flat roof
```
8. **服屋**
```
small clothing boutique, pale pink walls, magenta and white striped awning, glass door at the center, two display windows with mannequins, blank sign board on the roof edge, flat roof
```
9. **家具屋**
```
small furniture shop, beige walls, brown and white striped awning, wide glass display windows showing a sofa and a lamp, wooden door at the center, a small table and chair outside, blank sign board on the roof edge, flat roof
```
10. **薬屋**
```
small pharmacy, mint green and white walls, green and white striped awning, glass door at the center, a green cross sign on the corner, display windows with shelves, blank sign board on the roof edge, flat roof
```
11. **飲食店**
```
small Japanese diner, warm cream walls, red and white striped awning, dark blue noren curtain hanging at the entrance, wooden sliding door at the center, paper lantern beside the door, blank sign board on the roof edge, flat roof
```
12. **質屋**
```
small Japanese pawn shop, gray walls, dark gray and white striped awning, heavy wooden door at the center, small barred windows, blank square sign plate beside the door, flat roof
```
13. **交番**
```
tiny Japanese police box (koban), white walls, navy blue flat roof, a red round lamp above the entrance, glass front door at the center, blank sign plate above the door, square footprint
```
14. **大工小屋**
```
rustic wooden carpenter workshop, brown wooden plank walls, dark gable roof, large double barn doors at the center of the front, stacked lumber and logs beside the building, a sawhorse outside, blank wooden sign board above the doors
```
15. **商店街の入口のアーチ**
```
Japanese shopping street entrance gate, two red pillars and a horizontal banner board across the top with a blank face, small decorative lanterns hanging from the banner
```

### 優先度 3

16. **家畜小屋**
```
small red wooden barn, white trim, dark gable roof, large white double doors at the center of the front, a hay loft window above the doors
```
17. **牛** `cartoon dairy cow standing on four legs, white with black patches, friendly face`
18. **羊** `cartoon fluffy sheep standing on four legs, white wool, dark face and legs`
19. **鶏** `cartoon chicken standing, white feathers, red comb`
20. **木の柵** `wooden ranch fence section, two horizontal rails and two posts, 2 meters wide`
21. **干し草のロール** `round hay bale, golden straw texture`
22. **井戸** `old Japanese stone well with a small wooden roof and a bucket on a rope`
23. **木** `stylized round deciduous tree, thick trunk, fluffy green crown`(ほかに `stylized cone-shaped pine tree`・`stylized cherry blossom tree with pink crown`)
24. **ベンチ** `simple wooden park bench with metal legs`
25. **ゴミ箱** `green outdoor trash bin with a lid`
26. **街灯** `old-fashioned street lamp, black metal pole, warm lantern on top`

### 優先度 4(1つずつ。持ち物は、手のひらに乗る大きさ)

```
Japanese onigiri rice ball wrapped with a strip of nori seaweed, triangle shape
bag of potato chips, orange package, blank label, puffy bag
instant cup noodles with paper lid, red and white cup, blank label
triangle sandwich with lettuce, ham and cheese
Japanese bento box with lid open showing rice and side dishes
crumpled paper ball
small white medicine box with a red cross
cardboard shipping box with tape
simple wooden chair / potted indoor plant / floor lamp with fabric shade / low wooden coffee table / round patterned rug / wooden bookshelf filled with books / two-seater fabric sofa / flat-screen TV on a low stand / single bed with pillow and blanket
```

## 村全体の外観(Tripo ではなく、配置と画風で作る)

- 村の配置は、**目的ごとに地区を分けた**: 中心の広場(井戸)、北のオフィス街、東の大通りのコンビニ・大工小屋、東の**団地**、西の**住宅地**(家を建てる区画)、南の**商店街**、南西の**牧場**、西の畑・交番、南東の公園。
- 色合いは、**明るい昼の日本の田舎町**(淡い色の壁・赤茶や紺の屋根・緑の芝生・灰色の道)にそろえる。
- 全体の雰囲気を伝える絵(コンセプトアート)が要るときは、画像生成AIに、次の文章で描いてもらい、各建物の参考にする:
```
bird's-eye view of a small cozy Japanese countryside town, a central plaza with an old stone well, a short shopping street with colorful striped awnings, a row of three-story apartment buildings, a neighborhood of small family houses along a quiet street, a convenience store, a small police box, a red barn and fenced pasture with cows and sheep, green lawns and gray roads, stylized low-poly game art, soft pastel colors, sunny afternoon
```


## 1つ目: アパート(`田舎のアパート.glb`)

- 最初のもの(`apartment_512.glb`・`apartment_2k.glb`)は、**約474万三角形・約178 MB**で、重すぎた。512版と2k版の差は、テクスチャ(約0.2 MB と 1.8 MB)だけで、重さのほとんどは形(三角形の数)だった。アパートは5棟あるので、このままでは、村全体の150倍以上の三角形になる。
- 作り直した `田舎のアパート.glb` は、**約1.6万三角形・0.63 MB**・テクスチャ 512×512 が1枚。軽さは十分。
- `manifest.json` で、ファイル名を指定して読み込む(`{"apartment": {"file": "田舎のアパート.glb"}}`)。日本語のファイル名も読める。
- 確認ページで、**入口が正面(+z)に写っている**ので、向きの補正は要らない。ゲームでの大きさは、幅 7.1 × 高さ 8.5 × 奥行き 3.6 m(奥行きの浅い建物)。
- 看板(「アパート1」など)は、いまの形の壁の前(奥行き 8 m 想定)に付けていたため、モデルの前に浮いてしまう。**看板を、モデルの正面の面に付け直す**ようにした。建物の中にいる間は、元の位置(いまの形の壁の前)に戻す。
- テクスチャ 512 で、少し離れて見る分には、十分。近づくと、ぼやける(2k版にするかは、ゲームで近くから見て決める)。
