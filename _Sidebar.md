# [Datapack WIki](Home)
## 😎 コマンドメモ

### 1. 🎚️ 検知
　攻撃検知やクリック検知、視線先ブロック検知などの検知に関するコマンド。
   1. [**攻撃先やクリック先の検知**](01.001.Find-attacked-or-clicked-target)
   2. [**視線先のブロックやエンティティの探査**](01.002.Explore-objects-on-sight-line)
   3. [**進捗と二進数idを用いた対象探査**](01.003.Binary-access-with-advancement.md)
   4. [**進捗を使ったボタン/レバー右クリック検知**](01.004.Trigger-from-clicking-block)

### 2. 🧮 計算
　sinやcosなどの関数から、座標計算などの計算に関するコマンド。
   1. [**NBTのみを用いたカウンター**](02.001.Counter-using-only-NBT)
   2. [**NaNを作る**](02.002.Make-NaN)
   3. [**スコアの32項XOR**](02.003.32ary-xor-over-scores)
   4. [**ランダムアクセスデータ構造**](02.004.Random-access-data-structure)
   5. [**花や竹の位置計算**](02.005.flower-position)
   6. [**平面上の視点を計算**](02.006.Get-view-point-on-display)

### 3. 🦜 エンティティ
　tp、紐づけ、displayエンティティなどのエンティティに関するコマンド。
   1. [**ディスプレイエンティティについて**](03.001.Display-entity)
   2. [**<samp>falling_block</samp>の見た目を更新する**](03.002.Update-falling-block-appearance)

### 7. 🎄 装飾品
　コマンドを使って召喚する、家具やアマスタポーズなどのエンティティを使った小物。
   1. [**建築用**](07.001.Items-for-buildings)

### 8. 小ネタ/その他
　そのほか小ネタなど。
   1. [**クラッシュさせる**](08.001.Crash)
   2. [**set操作で要素を追加する**](08.002.Append-by-set)
   3. [**脱関数化によって第一級関数をエミュレートする**](08.003.Emulate-first-class-functions-via-defunctionalization)

### 9. 使用例
　これらのコマンドを用いて作る例。

## 🧐 検証メモ

### 10. 仕様/バグ検証
　個人的に気になって調べた仕様などのメモ。
   1. [**Unicodeテキストのエンコーディング**](10.001.Unicode-text-encodings)
   2. [**スタック安全性**](10.002.Stack-safety)
   3. [**エンティティの可視性**](10.003.Visibility-of-entities)
   4. [**クオータニオンとアフィン変換と特異値分解**](10.004.affine-transformation)

### 11. 負荷検証
　個人的に気になって調べた負荷に関するメモ。
   1. [**mchを使ったベンチマーク**](11.001.Benchmark)
   2. [**コマンドのエイリアスのオーバーヘッド**](11.002.Overheads-of-alias)
   3. [**`/execute run`のオーバーヘッド**](11.003.Overhead-of-execute-run)


## 🛠️ ツール
### 20. Visual Studio Code
　Visual Studio Code (通称:VSCode)でデータパック製作に使える便利な機能のメモ。
   1. [**Draw.ioを使ったフローチャート管理**](20.001.draw.io-with-vscode)