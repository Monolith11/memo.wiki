will translate later

# チャージスキル
## Bobbing / Weaving / Hammer Smash
ブラスターにはチャージ可能なスキルが存在し、それらのBase Charge Timeは480msです。  
この数値は、Charge Masteryにより減少させることができ、Advanced Charge Mastery Level 20で40%減少します。  
`480 * (1 - 0.4) = 288 -> rounded up to 300`  
  
フルチャージしたスキルで他のスキルをキャンセルすることができますが、後述します。

## Hyper Magnum Punch
Hyper Magnum Punchはチャージが可能なスキルですが、一般的なキーダウンスキルと同じように動作します。  
よって、キーダウンを開始すると他の行動が不能になります。また、キーダウン中はガード判定が付与されます。  
毎秒チャージ段階が増加しますが、このチャージ時間をCharge Masteryの効果で減少させることはできません。

# Skill linking
ブラスターのスキル連携は他のスキルでもよく用いられる**skipActionFrame**と、チャージによる強制キャンセルが存在します。  
厳密には**rwCancelInfo.x.cancelFrame**として設定されており、一部異なる仕様となっています。
* 連携可能となるFrameを変化させることができる
* 先行入力ができない
## cancelFrame
Combo Training IIを習得すると、5段階ごとにスキルの連携速度を1段階増加、10段階で2段階増加させます。  
この効果は**cancelFrame**の数値を減少させます。  
つまり、連携の速度が増加します。  
  
### 例
マグナムパンチ→ダブルファングと連携する時、マグナムパンチのcancelFrameは4です。  
Combo Trainningにより2段階減少して、cancelFrameは2となります。  
マグナムパンチのアニメーションは次の通りです。  
RWgauntletPunch
|Frame|Delay|
|---:|---:|
|0|90|
|1|120|
|2|150|
|3|120|
|4|120|
|5|60|

cancelFrameが2なので、Frame 0-1を合計し、Base Delayは210となります。  
これに攻撃速度が適用され、AS2なら180、AS0なら150となります。

## チャージキャンセル
フルチャージしたスキルで他のスキルをキャンセルすることができます。  
ただし、条件があり、一部のスキルはキャンセルすることができません。  
条件とは、キャンセルしたいスキルを使用してから150ms以上経過していることです。  

また、チャージスキルを使用すると以下のディレイが発生します。
* チャージスキルのキーを話した後、同じスキルがチャージ開始可能になるまでの時間 30ms
* Bobbing/Weavingをジャンプキャンセルした直後、攻撃スキル使用不可な時間 110ms
* Hammer Smashを使用した瞬間から300(not confirmed)-510msの間は他のスキル使用不可(pingに依存)
これらのディレイは同時に発生します。

# Skill Combo
前述の仕様を踏まえ、スキルコンボの説明をします。AS2基準とします。
## Magnum Punch - Double Fang Combo
|Time|Action|Condition|
|---:|---|---|
|0|Bobbing/Weaving Start Charging||
|80|Magnum Punch||
|260|Double Fang||
|300||Bobbing/Weaving Fully Charged|
|410|Bobbing/Weaving release||
|410|Jump Cancel|30msの間チャージ開始不可及び110msの間攻撃スキル使用不可|
|440|Back to first line|Now you can charge|

410の時点から110msカウントするので、最初の行に戻った後、80ms経過すると次のスキルを使用することができます。

## Shockwave Punch combo
|Time|Action|Condition|
|---:|---|---|
|0|Bobbing/Weaving Start Charging||
|80|Shockwave Punch||
|230|Bobbing/Weaving release||
|230|Jump Cancel|30msの間チャージ開始不可及び110msの間攻撃スキル使用不可|
|260|Back to first line|Now you can charge|

Shockwave PunchにはBobbing/Weavingへ連携するための情報が設定されており、90ms経過で連携できるはずですが、どうやら機能していないようです。  
しかし、フルチャージでなくてもキャンセル可能なため、キャンセルの最低ディレイ150msが設定されているものと考えられます。