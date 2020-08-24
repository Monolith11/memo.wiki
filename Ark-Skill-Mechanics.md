will translate later

# Gauge
なるべくクライアントに記載されている数値を使って、次のような仕様だと想定すると、実際のゲームプレイとほとんど同じ結果を得られます。
* Maximum Gauge 1000
* Tick rate 1020ms
* (Lef) Heal per tick 13 / 14.3 with hyper (テストから丸めはされないことが分かりました)
* (Specter) Consume per tick 23
## Creeping Terror / Endless Pain
これらのスキルは説明の通りキーダウン中にゲージが減少しなくなる効果があります。  
それに加えて、キーダウン終了と同時に2tick分のゲージを消費し、次のtickでのゲージ消費を防ぎます。  
よって、実質的に、キーダウン中はゲージが減少しない+1tick追加消費ということになります。

# Skill linking
Arkのスキル連携は、一般的な連携(skipActionFrame)と違い、cancelableTimeで実装されています。  
cancelableTimeによる連携は、スキル使用後、攻撃速度に関係なく、cancelableTimeの時間が経過するとキャンセルが可能になるというものです。(先行入力は不可)  
元々のdelayとcancelableTimeは以下の通りです。  

|Skill Name|Base Delay|Final Delay with AS2|Final Delay with AS0|cancelableTime|
|---|---:|---:|---:|---:|
|Lef|||||
|プレーンチャージドライブ|720|540|450|240|
|終わらない悪夢|720|540|450|560|
|スカーレットチャージドライブ|690|540|450|500|
|止められない衝動|720|540|450|560|
|ガストチャージドライブ|600|450|390|570|
|アビスチャージドライブ|810|630|510|720|
|Specter|||||
|終わらない凶夢1,2|720|540|450|240|
|終わらない凶夢3|720|540|450|180|
|消えない傷|630|480|450|500|
|止められない本能|720|540|420|560|
|満たされない飢餓感|990|750|450|660|
|這いずる恐怖(深淵の恐怖)|750|570|480|360|
|うごめく混沌|1080|810|690|720|
|終わりなき苦痛(深淵の番人)|1590|1200|1020|1050|

一部のスキルはFinal Delayの方がcancelableTimeより短いので、連携をすることが不可能になります。(実害はない)  
また、テストの結果から、プレーンチャージドライブと終わらない凶夢はベースのcancelableTimeにCombat Frenzy.zの210が加算されているものと考えられます。  
そしてCombat Frenzyのスタック数 * 70のcancelableTimeが減少します。  
ディレイの計算式は次のようになります。  
Plain Charge Drive: `240 + 210 - 70 * stack`  
Endless Ominous Dream 1,2: `240 + 210 - 70 * stack`  
Endless Ominous Dream 3: `180 + 210 - 70 * stack`  
  
Battle Frenzyを習得することはペナルティになるのではないか？と思う人がいるだろうが、実際のプレイだとそのようなことは起きないので安心しよう。
どうやら+210の部分はhard codingされているようだ。