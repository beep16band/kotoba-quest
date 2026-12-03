# コトバクエスト2 ～永遠の空へ～

中学3年「漢字のまとめ」・公立高校入試に向けた、ブラウザーで遊べる国語RPGです。
第1～4章でリリア姫救出まで完結。第4章のエピローグから、第5章以降へつなげられます。

## 遊ぶ
- GitHub Pages の公開先では `2/` を開きます。配布用の単体HTMLはファイルをChromeなどで開けば動きます。
- 地図を矢印キー、または画面の矢印で移動。人や手紙を調べてからボスの門へ。
- 「戦う」は読み書き、「特技」は熟語の構成、「呪文」は基礎と発展。逃走だけ時間つきの二択です。
- 進行と誤答の記録はブラウザー内に保存します。氏名等の入力や外部へのデータ送信はありません。

## 1,000問
既存46問＋追加954問（読み500、書き取り・送り仮名・使い分け375、熟語の構成79）。
入試演習は1セット最大10問です。読み・書きで「選択肢なし」をオンにすると、入力式になります。実際の入試問題の転載ではありません。公表された形式を参考に、短文・選択肢・解説を作成しています。都道府県別の出題回数を集計したものではありません。熟語の構成は中学校の復習項目です。

参考：
- [東京都教育委員会：令和8年度都立高校入試 出題の基本方針・国語](https://www.kyoiku.metro.tokyo.lg.jp/documents/d/kyoiku/r8_2_kokugo_01)
- [大阪府教育庁：令和8年度一般入学者選抜 学力検査問題・採点資料](https://www.pref.osaka.lg.jp/o180040/kotogakko/gakuji-g3/r08_ippan_mondai.html)

## 章・問題の拡張（編集用ZIP）
`chapters.json` の配列に新章を追加して `python upgrade.py` で再生成します。章のセーブには表示位置ではなく `slug` を使います。公開済みslugは変更せず、末尾に追加してください。
章のテンプレートは既存の章です。固有のslug、章題、登場人物、手がかり、ボス、報酬、18×12タイルの歩行マップを指定します。`S` は開始地点、`N` は手がかり、`E` は門。地形・装飾レイヤーと座標を合わせます。ボス画像や背景を新しく用意するまで既存のものを再利用できます。現在のTiled用4マップは `maps-tiled/` 内に同梱しています。
`vocab.tsv` と `structure.tsv` は作問元です。`python generate.py` でJSON・教員用CSVを生成し、`python upgrade.py` で単体HTMLと `public/` のGitHub Pages版を作ります。追加問題は既存IDを維持する方針です。
`node check.cjs` と `node check.cjs public` でゲームロジック・演習を確認できます。実機表示と実際の入試を置き換えるものではありません。

## マップ刷新版
4章の探索をすべて作り直しました。序章は初回に自動で始まり、タイトル画面の「序章を見る」でも再生できます。勇者は矢印キー・画面ボタンの押し続けで4方向に歩き、カメラが追従します。既存のセーブと問題1,000問はそのままです。

### 再ビルド
1. `python atlas-art.py` で加工済み地形図版を生成。
2. `python maps-art.py` で現在の4マップとTiledデータを生成。`maps-tiled-sfc/` にマップと対応タイルセットがあります。
3. `python visual-update.py` で単体HTMLと `public-sfc/` 版を生成。第5章以降は `chapters-sfc.json` の末尾に新しいslugで足します。
4. `node visual-check.cjs` と `node visual-check.cjs public` で動作確認。

## 素材
地形・人物：Little Workshop / Mozilla [BrowserQuest](https://github.com/mozilla/BrowserQuest)（[CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/)、地形加工・色替え・切り出しあり）。同梱の `public-sfc/ASSET-CREDITS.md` に詳細。戦闘の背景4枚と敵4体は、この版のために新規制作したドット絵です。

## 探索・戦闘改修版
建物の通行判定を外壁の形に合わせ、村の門を家の壁と重ならない場所に移設しました。焚き火は集落の脇、橋と谷は灯籠、砦は壁かけたいまつと石の火鉢です。戦闘は章別の横長背景と新しい敵のドット絵を使います。
戦闘用素材は `battle-source/` にあり、`python battle-render.py` で書き出せます。`node battle-check.cjs` と `node battle-check.cjs public` でロジックを確認できます。

## 戦闘演出とフィールド表示
ボスはフィールドに姿を見せます。手がかりを得て近づくと「戦う」「まだ戦わない」を選べます。戦いが終わると探索していた場所に戻り、結果をその景色の上に重ねます。コマンド・メッセージ・結果は黒地に白い角丸枠。命中時は敵のよろめきとダメージ数字を表示し、ゴーレムには石片が散る演出を追加しました。
ビルドは `python visual-update.py` の後 `python encounter-update.py`。GitHub Pages版のHTMLは `public-retro/index.html`。画像JS・問題バンクは直前の版と共通です。

## 新タイトル・勇者の成長
タイトルから「冒険を始める／続ける」「章を選ぶ」「序章を見る」「入試演習」「復習帳」を選べます。タイトルの絵とロゴは本作のオリジナルです。方向キーと Enter、クリックやタップに対応します。

戦闘の勝利で経験値（EXP）とゴールド（G）が増えます。装備画面で武器・防具を買い、手持ちの品を装備し直すこともできます。武器は通常攻撃・特技、防具は被ダメージに反映します。訓練場は何度でも利用できます。第1〜4章のボスに挑める最低レベルは順に Lv2／3／5／7。初期の数レベルは早く上がり、必要経験値は後ほど増えます。旧セーブの攻略状況と復習帳は維持され、攻略済みの章数に応じて成長データを初めて補います。

成長と装備の考え方は、[スクウェア・エニックス『ドラゴンクエストX』公式ガイドブックの経験値表](https://magazine.jp.square-enix.com/gamebooks/item/10_guide01/common/img/revision/pdf/DQX_ge.pdf)と[『ドラゴンクエストIII』公式サポートの装備案内](https://support.jp.square-enix.com/faqarticle.php?c=0&id=10581&kid=71424&la=0&page=0&pv=20&ret=faq&sc=0&so=0)を参考にしています。経験値・敵・装備の数値はこの4章向けの独自設計です。ドラゴンクエストのロゴ・音楽・キャラクターは使用していません。

`python title-update.py --growth` を実行すると、新タイトル・成長版の単体HTMLと `public-title/` のHTMLを生成できます。公開用の `visual-assets.js`、`battle-assets.js`、`bank.js` は前の版と共通です。
