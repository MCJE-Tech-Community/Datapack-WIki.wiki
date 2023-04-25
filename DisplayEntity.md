# 1. 🧱 ディスプレイエンティティについて 
1.19.4から追加されたディスプレイエンティティ(ブロックディスプレイ block_display、アイテムディスプレイ item_display、テキストディスプレイ text_display)についての解説です。  

   1.1. [ディスプレイエンティティとは](#what_is_display_entity)  
   1.2. [ディスプレイのNBT](#display_entity_nbt)  
   　・ [ブロックディスプレイ](#block_display_nbt)  
   　・ [アイテムディスプレイ](#item_display_nbt)  
   　・ [テキストディスプレイ](#text_display_nbt)  
   　・ [ディスプレイ共通](#common_display_nbt)  
   1.3. [ディスプレイの変形(transformation)](#transformation)  
   1.4. [クオータニオンと回転行列とアフィン変換](#affine)  
   1.5. [補間アニメーション(interpolation)](#interpolation)  

[▲トップへ戻る](#top)
## 1.1. ディスプレイエンティティとは <a id="what_is_display_entity"></a>
　ディスプレイエンティティとは、1.19.4(のスナップショット)から追加された新たなエンティティで「ブロックディスプレイ(block_display)」, 「アイテムディスプレイ(item_display)」, 「テキストディスプレイ(text_display)」の三種類が存在します。それぞれブロック、アイテム、テキストをマイクラ上に表示することができ、当たり判定などは全くない本当に表示のためだけのエンティティとなります。用途が用途なため、通常のエンティティよりもゲームに与える負荷は少なく、比較的大量に設置することができるという興味深い特徴があります。  
　この章では、ディスプレイを扱う上での基本的な話から数学的な話、いろいろ触って得た知見等について共有したいと思います。

<img src="images/03/01_001.png" height="250px"></img>    
▲左からblock_display, item_display, text_display  

### 結局どんなもん？
　まず、結論から簡潔に列挙しますが、  
- 当たり判定は無い。攻撃も受けないし押し出しもない。
- 存在が軽い。  
- 描画の更新頻度が高く、tpしたときの見た目が比較的早くついて来る[[1]](#ref_1)。  
- 補間機能を使って滑らかに変形するアニメーションができる。
- エンティティの存在位置とディスプレイの表示位置をずらせる。
- block_displayは角、item_displayは中心、text_displayは中心下端が原点。
- item_displayでもたいていのブロックは表現でき、原点も中心なので扱いやすいかも。
- 変形の適用順はright_rotation→scale→left_rotation→translation→Rotation(NBT)→Pos(NBT)のイメージ
- 変形(transformation)の指定はコンパウンド形式と長さ16のリスト形式の二種類の方法がある。
- 回転の指定はクオータニオンとaxis-angleの二種類の方法がある。
- 補間(interpolation)は召喚直後だと効かない。
- いくつもの軸で回転をしたい場合は工夫が必要。
- 数学的に関係しているキーワードは「クオータニオン」「回転行列」「アフィン変換」あたり。
- 応用的にfloatの四則演算ができる。
- テキストディスプレイは発光しない。

といったところでしょうか。詳しく見ていきましょう。

[▲戻る](#display_entity)
## 1.2. ディスプレイのNBT <a id="display_entity_nbt"></a>  
まず、先の写真に写っている3体のディスプレイを召喚するコマンドを載せておきます。  
```display.mcfunction
# block_display
summon block_display ~ ~ ~ {block_state:{Name:"minecraft:crafting_table"}}
# item_display
summon item_display ~ ~ ~ {item:{id:"minecraft:diamond_sword",Count:1b}}
# text_display
summon text_display ~ ~ ~ {text:'{"text":"I am text_display"}'}
```

では、ディスプレイエンティティのNBTについてみていきましょう。NBTの構文については公式wiki[[2]](#ref_2)の方にすべて記載されているので、目を通すことをオススメします。

### ブロックディスプレイ <a id="block_display_nbt"></a>  
- **`block_state:{Name:"<block id>",Properties:{<key>:<value>,...}}` ...表示するブロックの設定**  
   　`Name`にブロックのid、`Properties`にブロックのステート(oak_stair[shape=...]のように設定するやつ。狭義のblock_state。)を設定します。ただし、block_displayに映らないブロックや反映されないステートもいくつかあるため注意。ブロックディスプレイに表示されないものとしては「プレイヤーの頭(player_head)」「看板(sign)」「バナー(banner)」「水やマグマなどの流体」などがあります。また、ブロックディスプレイはブロックのnbtを設定することはできません。  

   <img src="images/03/01_002.png" height="250px"></img>    
   ▲ブロックディスプレイ(左)、ステートを設定したもの(右)  

▼block_displayの召喚例  
```block_display.mcfunction
# ブロックだけ
summon block_display ~ ~ ~ {block_state:{Name:"minecraft:crafting_table"}}
# ステートも設定
summon block_display ~ ~ ~ {block_state:{Name:"minecraft:oak_stairs",Properties:{shape:"inner_right"}}}
```  


[▲戻る](#display_entity)
### アイテムディスプレイ <a id="item_display_nbt"></a>  

- **`item:{id:"<item id>",Count:1b,tag:{...}}` ...表示するアイテムのデータ**  
   item_displayはそのほかのアイテム系のnbtと同じ形式。`Count`を`1b`にしないと表示されないので注意。  

   <img src="images/03/01_003.png" height="250px"></img>    
   ▲アイテムディスプレイ(左)、エンチャント付きアイテム(右)  

- **`item_display` ...表示されるモデルのタイプ**  
   　アイテムは手や頭に装備したときやインベントリのGUI上、ドロップさせたときなど表示させ方を変えることができ、リソースパックで設定されています。このnbtはどの状態で表示させるかを設定できるもので、`none`=未変形のモデル、`fixed`=額縁、`gui`=インベントリ、`head`=頭に装備したとき、`firstperson_righthand` `firstperson_lefthand` `thirdperson_righthand` `thirdperson_lefthand`=左/右の手に持った時の一人称/三人称始点の表示にそれぞれ対応しています。ブロックのアイテムを`none`で表示すると1m立方のブロックとほぼ同じ見た目のものが表示されるので、ブロックディスプレイの代わりに使うことも可能。また地図こと`filled_map`は`fixed`にしたり`firstperson_righthand`にしたりしても地図が表示されることはないようです。  

   <img src="images/03/01_004.png" height="250px"></img>    
   ▲左から`none`、`fixed`、`gui`、`firstperson_righthand`  

▼item_displayの召喚例  
```item_display.mcfunction
# アイテムだけ
summon item_display ~ ~ ~ {item:{id:"minecraft:diamond_sword",Count:1b}}
# アイテムのnbtも設定
summon item_display ~ ~ ~ {item:{id:"minecraft:diamond_sword",Count:1b,tag:{Enchantments:[{id:"sharpness",lvl:1}]}}}
# アイテムの見た目を変更
 # none
 summon item_display ~ ~ ~ {item:{id:"minecraft:grass_block",Count:1b},item_display:"none"}
 # fixed
 summon item_display ~ ~ ~ {item:{id:"minecraft:grass_block",Count:1b},item_display:"fixed"}
 # gui
 summon item_display ~ ~ ~ {item:{id:"minecraft:grass_block",Count:1b},item_display:"gui"}
 # firstperson_righthand
 summon item_display ~ ~ ~ {item:{id:"minecraft:grass_block",Count:1b},item_display:"firstperson_righthand"}
```  

[▲戻る](#display_entity)
### テキストディスプレイ <a id="text_display_nbt"></a>  

- **`text:'{"text":"<text>"}'` ...表示するテキスト**  
   text_displayのテキストはJSON形式。`"score"`や`"nbt"`なども利用でき、看板と同じく自動的にresolveされる(`"text"`に変換される)。

- **`background` ...テキストディスプレイの背景色**  
   　ARGB(透明度+RGB)のカラーコードを(符号付き32bitの)int型に変換して設定する。完全な透明にするなら値を0、不透明にしたいならとりあえず値をマイナスにするとよかったりする。計算は面倒なので検索したら出てくる16進数→10進数変換(符号有の32bitのint)ができるサイト[[5]](#ref_5)などで変換してしまうのがいい。

   <img src="images/03/01_005.png" height="250px"></img>    
   ▲下から0(#00000000), -65536(#FFFF0000), 1727987712(#66FF0000)  

- **`default_background` ...強制的にディスプレイの背景色をデフォルト(透明なグレー)にするかどうか**  
   `true`の場合、前述の`background`の設定にかかわらず背景色をデフォルト設定にする。  

   <img src="images/03/01_006.png" height="250px"></img>    
   ▲`false`(下) `true`(上)  

- **`text_opacity` ...テキストの透明度**  
   背景ではなくテキストの透明度を0\~255 (又は-128\~127)で設定できる。0が一番透明で255(-1)が不透過になる。ただ現状は0~3にすると反映されず不透過になるので注意。

   <img src="images/03/01_007.png" height="250px"></img>    
   ▲下から0, 3, 4, 50, 100, 150(-106), 255(-1)  

- **`line_width` ...幅の上限設定**  
   テキストがある程度長くなると改行文字を入れなくても勝手に改行され、これはその幅を指定できる。  

   <img src="images/03/01_008.png" height="250px"></img>    
   ▲200(下) 30(上)  

- **`alignment` ...テキストをどっちに寄せるか**  
   テキストが複数行にわたる場合に、`left`:左 `center`:中央 `right`:右 のどこに寄せるかを指定できる。あくまで幅に対して短い行の配置の話で、一番長い行は中心に配置されるので注意。

   <img src="images/03/01_009.png" height="250px"></img>    
   ▲下から`left` `center` `right`  

- **`see_through` ...壁越しでも見えるようにするか**  
   `true`にすると壁越しやエンティティ越しでも見えるようになる。  

   <img src="images/03/01_010.png" height="250px"></img>    
   ▲`false`(左) `true`(右)  

- **`shadow` ...テキストに影を付けるか**  
   `true`にすると、テキストに黒い影がつき立体的な文字になる。エンティティの影の方ではないので注意。

   <img src="images/03/01_011.png" height="250px"></img>    
   ▲`false`(左) `true`(右)  

▼text_displayの召喚例  
```text_display.mcfunction
# テキストだけ
summon minecraft:text_display ~ ~ ~ {text:'{"text":"Hello World!"}'}
# 背景色 赤
summon minecraft:text_display ~ ~ ~ {text:'{"text":"Hello World!"}',background:1727987712}
# 強制デフォルト背景
summon minecraft:text_display ~ ~ ~ {text:'{"text":"Hello World!"}',default_background:true}
# テキストの透明度
summon minecraft:text_display ~ ~ ~ {text:'{"text":"Hello World!"}',text_opacity:100b}
# テキストの幅上限
summon minecraft:text_display ~ ~ ~ {text:'{"text":"Hello World!"}',line_width:30}
# テキストを右寄せ
summon minecraft:text_display ~ ~ ~ {text:'{"text":"Hello World!\\nHello!"}',alignment:"right"}
# 壁越しでも見える
summon minecraft:text_display ~ ~ ~ {text:'{"text":"Hello World!"}',see_through:true}
# 影を付ける
summon minecraft:text_display ~ ~ ~ {text:'{"text":"Hello World!"}',shadow:true}
```  

[▲戻る](#display_entity)
### 共通 <a id="common_display_nbt"></a>  

- **`transformation` ...ディスプレイの変形**   
   　ディスプレイの変形を指定するnbt。移動、回転、拡大縮小、せん断(回転と拡大縮小の組み合わせ)といった変形が可能で、台形や円すいのような変形はできません。詳しい解説は[こちら](#transformation)の章で。

- **`start_interpolation` `interpolation_duration` ...ディスプレイの補完アニメーションの設定**   
   　ディスプレイの変形や色などが変化したときに、時間をかけて変化させるかどうかを決めるNBT。詳しい解説は[こちら](#interpolation)の章で。

- **`billboard` ...ディスプレイが常にプレイヤーの方を向くようにするかどうか**  
   　ディスプレイがプレイヤーの視点の方を常に向くようにするかどうかを選べます。`fixed`=回転させない `center`=上下左右どの方向にも回転する `horizontal`=上下方向にのみ回転する `vertical`=左右方向にのみ回転する、となっています。(回転の基準を表している)

   <img src="images/03/01_012.gif" height="250px"></img>  
   ▲左から`fixed` `center` `horizontal` `vertical`

- **`view_range` ...ディスプレイの表示距離**  
   　プレイヤーがどれほどディスプレイから離れたら表示されなくなるかをある程度設定できます。プレイヤー側の描画距離やエンティティ演算距離などの設定も関係してくるため、厳密な半径を指定することはできません。

- **`shadow_radius` `shadow_strength` ...ディスプレイエンティティの影の半径と強さ**  
   　ディスプレイエンティティが地面に映し出す影の大きさや強弱を設定します。エンティティの影は地面との距離や観測側-被観測側同士の距離などで映る濃さが変わります。そのためか、あまり大きくしすぎると描画負荷が高くなるので注意。  

   <img src="images/03/01_013.png" height="250px"></img>    
   ▲左から`shadow_radius`が0、1、2  
   
   <img src="images/03/01_014.png" height="250px"></img>    
   ▲左から`shadow_strength`が0、1、10    

- **`brightness:{block:10,sky:10}` ...ディスプレイの明るさ**  
   　ディスプレイの表示の明るさを変更します。従来、エンティティは周囲の環境の明るさに合わせて見た目の明るさも変わるものですが、これを設定したディスプレイは明るさが固定されます。省略した場合は従来通り環境の明るさになります。指定する際は、`block`と`sky`両方の値を指定しなくてはいけません。`block`と`sky`の差異については正直わかりませんでした。何かレンダリング上で区別できる可能性はあるかもしれません。(若干影の色が`sky`の方が黒っぽく、`block`は赤っぽい感じがします。)

   <img src="images/03/01_015.png" height="250px"></img>    
   ▲左から`{sky:0,block:15}` `{sky:0,block:10}` `{sky:0,block:5}`  

- **`glow_color_override` ...発光エフェクトが付いた時の色**  
   　発光エフェクトを付けた時の色を設定できます。文字列のカラーコードではなく、RGBを10進数の数値に変換して入力する必要があります。チーム等に所属させて変えた色まで上書きすることができます。0に設定するとデフォルト設定となりチームなどに依存した色になります。テキストディスプレイはモデルを持たないため発光しません。計算は面倒なので検索したら出てくる16進数→10進数変換(符号有の32bitのint)ができるサイト[4](#ref_4)などで変換してしまうのがいい。

- **`height` `width` ...ディスプレイエンティティの描画範囲**  
   　ディスプレイエンティティの座標を基準に描画範囲を設定できるみたいですが、あまり影響を確かめることができませんでした。

▼設定例  
```common_display.mcfunction
# billboardを"center"
summon minecraft:text_display ~ ~ ~ {text:'{"text":"center"}',billboard:"center"}
# view_rangeを15
summon minecraft:text_display ~ ~ ~ {item:{id:"minecraft:diamond_sword",Count:1b},view_range:15}
# エンティティの影の設定
summon minecraft:text_display ~ ~ ~ {item:{id:"minecraft:diamond_sword",Count:1b},shadow_radius:2,shadow_strength:2}
# 表示の明るさの設定
summon minecraft:block_display ~ ~ ~ {block_state:{Name:"minecraft:grass_block"},brightness:{block:0,sky:15}}
# glow_color_overrideを赤
summon minecraft:text_display ~ ~ ~ {item:{id:"minecraft:diamond_sword",Count:1b},glow_color_override:"red"}
# 壁越しでも見える
summon minecraft:text_display ~ ~ ~ {text:'{"text":"Hello World!"}',see_through:true}
```  

[▲戻る](#display_entity)
## 1.3. ディスプレイの変形(transformation) <a id="transformation"></a>  
   様々な記法があるので、一旦ざっと例を挙げてみます。
   ```
   transformation:[1f,0f,0f,0f,0f,1f,0f,0f,0f,0f,1f,0f,0f,0f,0f,1f]
   transformation:{translation:[0f,0f,0f],left_rotation:[0f,0f,0f,1f],scale:[1f,1f,1f],right_rotation:[0f,0f,0f,0f]}
   transformation:{translation:[0f,0f,0f],left_rotation:{axis:[1f,0f,0f],angle:0f},scale:[1f,1f,1f],right_rotation:[0f,0f,0f,0f]}
   transformation:{translation:[0f,0f,0f],left_rotation:{axis:[1f,0f,0f],angle:0f},scale:[1f,1f,1f],right_rotation:{axis:[1f,0f,0f],angle:0f}}
   ```  
### transformation
   　`transformation`はリスト型かコンパウンド型の二種類があり、数値はすべてfloat型です。召喚するときはどちらの形式でも**すべての要素を指定**しないと召喚時に変形を適用することができません。また入力は様々な記法を受け付けていますがNBTとしてはコンパウンド形式に変換されて保存されます。したがって、リストで入力したからといってリストで情報を取り出せるわけではありません。  
   - **`transformation:[1f,0f,0f,0f,0f,1f,0f,0f,0f,0f,1f,0f,0f,0f,0f,1f]`**  
   16個の数値を持ったリスト形式。これは4×4のアフィン変換行列を1列で表現したもので、アフィン変換については[こちらの章](#affine)で説明します。  

   - **`transformation:{translation:[0f,0f,0f],left_rotation:[0f,0f,0f,1f],scale:[1f,1f,1f],right_rotation:[0f,0f,0f,0f]}`**  
      ・ [**`translation`**](#display_translation) ...移動。ディスプレイの存在位置を変えずに表示位置をずらします。  
      ・ [**`left_rotation`**](#display_rotation) ...回転。ディスプレイの表示位置を原点として回転させます。拡大縮小後に適用される回転。  
      ・ [**`scale`**](#display_scale) ...拡大縮小。ディスプレイを各軸方向に拡大縮小させます。  
      ・ [**`right_rotation`**](#display_rotation) ...回転。ディスプレイの表示位置を原点として回転させます。拡大縮小前に適用される回転。  
   4つのサブデータを持ったコンパウンド形式。サブデータについては後述します。  
   
   　またディスプレイエンティティは下の写真のように、基本的にはブロックディスプレイは角、アイテムディスプレイは中心、テキストディスプレイは中央下辺がエンティティの存在位置でありモデルの原点になります(青い線がエンティティの視線、青い線の根本が視点を表している。)。後述する変形は基本的にこの原点を起点に変形します。  
   
   <img src="images/03/01_016.png" height="250px"></img>    
   ▲左からブロックディスプレイ、アイアイテムディスプレイ、テキストディスプレイ    

### translation <a id="display_translation"></a>  
   エンティティが共通で持っているNBTの`Pos`と異なり、`translation`はエンティティの位置に対するモデルの表示位置を設定します。デフォルトは`translation:[0f,0f,0f]`です。
   
   <img src="images/03/01_017.png" height="250px"></img>    
   ▲左から`[0f,0f,0f]` `[0.5f,0f,0f]` `[0f,0.5f,0f]` `[0f,0f,0.5f]`  

   後述の拡大縮小や回転の後に適用されるので、回転や拡大縮小の原点が移動することはありません。ただし、エンティティ共通のNBTである`Rotation`があるため、translationで位置を変えた後に回転させることはある程度可能です。

   <img src="images/03/01_018.gif" height="250px"></img>    
   ▲`translation:[0f,0f,1f]`の状態で`left_rotation`を変化させた場合(左)と`Rotation`を変化させた場合(右)  

### scale <a id="display_scale"></a>  
   　ディスプレイをx,y,z軸方向に拡大縮小させます。デフォルトは`scale:[1f,1f,1f]`です。  

   <img src="images/03/01_019.png" height="250px"></img>    
   ▲左から`[1f,1f,1f]` `[0.5f,1f,1f]` `[1f,2f,1f]` `[1f,1f,10f]`  

   `left_rotation`の前、`right_rotation`の後に適用され、それによってせん断変形をすることができます(後述)。

### left_rotation / right_rotation <a id="display_rotation"></a>  
   　ディスプレイをモデルの原点を起点に回転させます。`left_rotation`と`right_rotation`はよくある角度3つを用いた表現ではなく、回転軸と一つの角度によって回転を表現します(axis-angleとか言われる[[3]](#ref_3))。それにも、**クオータニオン(quaternion)** と **軸-回転(axis-angle)** の二通りの指定方法があります。
   - **`left_rotation:[0f,0f,0f,1f]`**  
   　クオータニオンを表すリスト形式。クオータニオンには様々な定義がありますが、マイクラにおいては前3つが実部に相当し、後ろの1つが虚部に相当します。

   - **`left_rotation:{axis:[1f,0f,0f],angle:0f}`**  
     ・ **`axis`** ...回転軸。  
     ・ **`angle`** ...回転角度  
   　軸と回転の情報を指定するコンパウンド形式。`axis`は長さが1となるようなベクトルにしないとディスプレイの拡大縮小に影響してしまうので注意が必要です。  
   長いという欠点を覗けば後者の方が直感的に指定できるためオススメしますが、こちらも入力後はクオータニオン形式に自動的に変換されるようになっています。  

---
[1]. intsucさんのツイート https://twitter.com/intsuc/status/1625891987152068608 <a id="ref_1"></a>  
[2]. Minecraft Wiki Fandom 「Display」https://minecraft.fandom.com/wiki/Display <a id="ref_2"></a>    
[3]. Wikipedia「Axis-angle」https://en.wikipedia.org/wiki/Axis%E2%80%93angle_representation <a id="ref_3"></a>  
[4]. Qiita 「クォータニオン (Quaternion) を総整理！ ～ 三次元物体の回転と姿勢を鮮やかに扱う ～」 https://qiita.com/drken/items/0639cf34cce14e8d58a5 <a id="ref_4"></a>  
[5]. 「2進数、8進数、10進数、16進数相互変換ツール」 https://hogehoge.tk/tool/number.html <a id="ref_5"></a>  
