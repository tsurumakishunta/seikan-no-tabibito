# 星環の旅人

**[ブラウザーで遊ぶ](https://tsurumakishunta.github.io/seikan-no-tabibito/)**　·　[English](#english)　·　[もうひとつのデモ「星降る庭」](https://tsurumakishunta.github.io/hoshifuru-niwa/)

光る星図の上で6人の旅人から1人を選ぶ3Dデモです。ルミは右側の一番下、クラゲの紋章が付いた「VI」の肖像から選べます。決定するとカメラが近づき、旅人の紋章が現れます。

[![光る星図でウインクするルミと6人の肖像](screenshots/selection.png)](https://tsurumakishunta.github.io/seikan-no-tabibito/)

## 遊び方

1. **スタート**を押して、手のひらに浮かぶ星から選択画面へ進みます。
2. 右側の肖像を選びます。上下のスワイプや矢印キーでも切り替えられます。
3. 旅人を左右にドラッグすると回転します。タップでポーズを再生し、マウスホイールで表示の大きさを調整できます。
4. **この旅人に決める**を押すと「旅の契り」の演出が始まります。「デモ終了」のあと、自動で最初の画面に戻ります。

| 操作 | キーボード |
| --- | --- |
| 開始・決定 | Enter / Space |
| 前の旅人・次の旅人 | ↑ / ↓ または ← / → |
| スタート画面に戻る | Esc |

右上で効果音と全画面表示を切り替えられます。全画面ボタンは対応ブラウザーで表示されます。

## 6人の旅人

最初の5人は「こもれびの村」の主人公のモデルを使い、コハルは元の配色です。6人目のルミは専用モデルで、選択時にウインク、決定時にハートのポーズを見せます。肩書きとプロフィールはデモ用の仮設定です。

| 旅人 | 肩書き | 紋章 |
| --- | --- | --- |
| コハル | 木漏れ日の案内人 | 光 |
| ミオ | 月影の水先人 | 月 |
| アカネ | 夕映えの絵描き | 花 |
| スイ | 若葉の風使い | 風 |
| シオン | 宵星の記録者 | 星 |
| ルミ | 深海の探索者 | 海 |

## 動作環境

WebGL 2 と DecompressionStream に対応するブラウザーで遊べます。オフラインで遊ぶ場合は、リポジトリの ZIP を展開し、`docs/index.html` を開いてください。ゲームに必要なデータはこのファイルに含まれています。

## 使用技術と利用条件

Three.js と @pixiv/three-vrm でモデルを表示し、VRMA で動きを付けています。肖像は起動時にモデルから生成します。星図は Canvas、粒子と空はシェーダー、紋章は SVG、効果音は Web Audio で作成しています。制作アプリとの接続は不要です。

ルミの3Dモデルは tsurumakishunta が制作しました。ハートのしぐさは「一畳のくつろぎタイム」の[手でハート](https://blogger.kinkuman.net/p/vrma.html?m=0)（[CC0](https://creativecommons.org/publicdomain/zero/1.0/)）をもとに、指の動きと表情をルミに合わせて調整しています。

このデモの公開に伴う独自コード・画像・3Dモデル・モーションへの追加の利用許諾はありません。第三者のライブラリとフォントには[各ライセンス](THIRD_PARTY_NOTICES.md)が適用されます。

---

## English

### Astral Voyagers

**[Play in your browser](https://tsurumakishunta.github.io/seikan-no-tabibito/)** · [Companion demo, Starlit Garden](https://tsurumakishunta.github.io/hoshifuru-niwa/)

Choose one of six travelers on a glowing star chart. To select Lumi, choose the bottom portrait marked VI with a jellyfish emblem. Confirm your choice to see the camera move in and the traveler’s seal appear.

[View the character selection screenshot](screenshots/selection.png)

### How to play

1. Press **スタート** (Start) to move from the floating star to the selection screen.
2. Select a portrait on the right, swipe vertically or use the arrow keys.
3. Drag horizontally to rotate the character, tap to replay the pose or use the mouse wheel to zoom.
4. Press **この旅人に決める** (Confirm traveler) to see the seal animation. The demo returns to the title after **デモ終了** (End of demo).

| Action | Keyboard |
| --- | --- |
| Start or confirm | Enter / Space |
| Previous or next traveler | ↑ / ↓ or ← / → |
| Return to the title | Esc |

Use the top-right controls for sound effects and fullscreen where supported. The interface is in Japanese.

### Six travelers

The first five travelers share the model of the protagonist of Komorebi Village. Koharu wears the original colors. Lumi has her own model, a wink on selection and a heart pose on confirmation. Roles and biographies are provisional.

| Traveler | Role | Seal |
| --- | --- | --- |
| Koharu | Guide of the sunlit grove | Light |
| Mio | Moonlit navigator | Moon |
| Akane | Painter of the sunset | Flower |
| Sui | Keeper of the spring breeze | Wind |
| Shion | Chronicler of the evening star | Star |
| Lumi | Explorer of the deep | Sea |

### Requirements

Use a browser with WebGL 2 and DecompressionStream. To play offline, extract the repository ZIP and open `docs/index.html`. The file contains everything needed to run the demo.

### Technology and usage

Three.js and @pixiv/three-vrm render the character with VRMA animations. The portraits are rendered at startup. The star chart uses Canvas, the sky and particles use shaders, the seals use SVG and Web Audio synthesizes the sound effects. The demo runs independently of the character creation software.

Lumi’s 3D model was created by tsurumakishunta. Her heart gesture adapts the [手でハート pose](https://blogger.kinkuman.net/p/vrma.html?m=0) from 一畳のくつろぎタイム ([CC0](https://creativecommons.org/publicdomain/zero/1.0/)), with finger movements and facial expressions tailored to Lumi.

No additional license is granted for the original code, images, 3D models or animations. Third-party libraries and fonts retain their [respective licenses](THIRD_PARTY_NOTICES.md).
