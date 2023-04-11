# **検知**
攻撃やクリックなどをしたときにコマンドを実行したい時、攻撃やクリックしたときにされた側のモブを基準に何かしたい時、視線先のエンティティやブロックに何かしたい時などのやり方と使えるコマンドです。
最近は公式から用意されている検知方法も増えてきていますが、右クリック検知や移動検知などまだかなり不便なところも多いため、ここでは現状できることとできない事も軽く説明しながら、私の知っている範囲でメモっておきます。

---
## **目次**<a id="contents"></a>   
1. [**何かをしたときにコマンドを実行**](#run_commands_when_do_something)  
   *攻撃,右クリック,移動などなどをしたときにコマンドを実行する*
2. [**攻撃先やクリック先の探査**](#find_attacked_or_clicked_target)
3. [****](#how_to_make)

---
## :eyes: **何かをしたときにコマンドを実行**<a id="run_commands_when_do_something"></a>  
1. [攻撃](#when_attack)
2. [エンティティ(村人など)を右クリック](#when_click_villager)
3. [ブロック(チェストなど)を右クリック](#when_click_block)
4. [アイテムを右クリック](#when_click_item)
5. [ジャンプや移動](#when_move)
6. [その他](#when_others)

---
## :crossed_swords: **攻撃/クリックした先のエンティティ探査**<a id="find_attacked_or_clicked_target"></a>  
　あるプレイヤーがモブを攻撃した時、あるいは村人などを右クリックしたときに、その攻撃されたモブ/クリックされた村人を起点にコマンドを実行したいときのやり方。以外にもどちらも簡単に正確に、という方法はまだなく、ある程度妥協したやり方しかないのであしからず。
  
 **■攻撃先を見つける**  
1. **プレイヤーの攻撃時にNBTのHurtTimeを確認する**  
　モブは基本的に、攻撃されるとHurtTimeというNBTが10sになる。その後、1tick経過するごとに勝手に10s→9s→8s→...と減少する仕様になっている。なので、モブが攻撃された瞬間かどうかはHurtTime:10sで検知できる。プレイヤーが複数いたり、別の要因でモブがダメージを受けることが多い場合は誤検知が起こりやすいので注意。厳密さを求める人には後で説明するon attakerを使ったやり方がオススメ。  
 例:攻撃されたモブの位置にparticleを表示する  
```mcfunction:attacker.mcfunction
execute at @e[nbt={HurtTime:10s}] run particle minecraft:angry_villager ~ ~1 ~ 0 0 0 0 1
```

2. **on attackerを利用して簡単に確実に検知する**  
　前述の方法で、モブが攻撃された瞬間かどうかを確認することはできるので、攻撃された側から攻撃側へ実行者を移すことができるサブコマンド`execute on attaker`を利用してより正確な検知をしてみる。以下のコマンドを攻撃した側から攻撃した瞬間に実行すると攻撃された側を基準にコマンド実行ができる。  
 
```mcfunction:attacker.mcfunction  
#> attacker.mcfunction
# 攻撃者にタグをつける
tag @s add attacker 
# エンティティ側から攻撃者を参照し、先ほどつけたタグがあるかどうかをstoreを使って確認する
execute as @e[nbt={HurtTime:10s}] store success score @s <objective> on attacker if entity @s[tag=attacker]  
# storeで1が返ってきたエンティティが攻撃先のもの 実行されるfunction内でスコアは0に戻しましょう
execute as @e[scores={<objective>=1}] at @s run function <namespace>:attacked
# タグも消す
tag @s remove attacker
```  
```mcfunction:attacker.mcfunction
#> attacked.mcfunction
# 好きなコマンドを書く
particle minecraft:angry_villager ~ ~1 ~ 0 0 0 0 1
# スコアが残らないように消す
scoreboard players reset @s objective
```  

スコアを使ってたり重そうな@e探査を二回してたりと美しくないけど、これで攻撃先を見つけることができる。  
predicateが使えそうだが、predicateにある攻撃者検知は進捗内でしか機能しないようなので実は使えない。(一応バグ報告はされているらしい)  
  
**■クリックした先の村人をみつける**  
1. **村人の数だけ進捗を作る**  
　RPGなど村人の数が限られているのであればこのやり方が一番いい。進捗は`player_interacted_with_entity`の条件を使えばよい。作り方は割愛。  
増やしすぎると大変だし重くなりそうなのでうまく使い分けよう。  

2. **視線上の一番近い村人を選ぶ**  
 攻撃先検知とは違って、クリックされた村人はクリックされてもNBTが変化したりはしないため、一工夫する必要がある。視線上の村人を探すのもその一つの方法。視線先にいるモブの探査方法は別の章を参照。
 
3. **特殊なidと進捗を使って正確にみつける**
　二進数化した特殊なidと進捗を使った、原理的に絶対誤検知の起きない方法。村人以外でも、進捗が反応するエンティティ相手に利用できる。
