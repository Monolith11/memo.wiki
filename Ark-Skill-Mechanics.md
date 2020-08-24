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
|プレーンチャージドライブ|123|456||
|スカーレットチャージドライブ|123|456||
|ガストチャージドライブ|123|456||
|アビスチャージドライブ|123|456||
|Specter|||||
|aaa|123|456||
|aaa|123|456||
|aaa|123|456||
|aaa|123|456||