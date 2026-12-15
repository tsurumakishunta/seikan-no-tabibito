# 星環の旅人

**[ブラウザーで遊ぶ](https://tsurumakishunta.github.io/seikan-no-tabibito/)**　·　[English](#english)　·　[もうひとつのデモ「星降る庭」](https://tsurumakishunta.github.io/hoshifuru-niwa/)

光る星図の上で旅人を選ぶ3Dデモです。右側の肖像を選ぶと、衣装や髪の色、ポーズ、足元の光が変わります。決定するとカメラが近づき、その旅人の紋章が現れます。

[![光る星図の上で手を振るコハルと右側の旅人一覧](screenshots/selection.png)](https://tsurumakishunta.github.io/seikan-no-tabibito/)

## 遊び方

1. **スタート**を押して、手のひらに浮かぶ星から選択画面へ進みます。
2. 右側の肖像を選びます。上下のスワイプや矢印キーでも切り替えられます。
3. 主人公を左右にドラッグすると回転します。タップでポーズを再生し、マウスホイールで表示の大きさを調整できます。
4. **この旅人に決める**を押すと「旅の契り」の演出が始まります。「デモ終了」のあと、自動で最初の画面に戻ります。

| 操作 | キーボード |
| --- | --- |
| 開始・決定 | Enter / Space |
| 前の旅人・次の旅人 | ↑ / ↓ または ← / → |
| スタート画面に戻る | Esc |

右上で効果音と全画面表示を切り替えられます。全画面ボタンは対応ブラウザーで表示されます。

## 5つの姿

「こもれびの村」の主人公の3Dモデルを共通で使用しています。コハルは元の配色です。名前とプロフィールはデモ用の仮設定です。

| 旅人 | 肩書き | 紋章 |
| --- | --- | --- |
| コハル | 木漏れ日の案内人 | 光 |
| ミオ | 月影の水先人 | 月 |
| アカネ | 夕映えの絵描き | 花 |
| スイ | 若葉の風使い | 風 |
| シオン | 宵星の記録者 | 星 |

## 動作環境

WebGL 2 対応のブラウザーで上のリンクを開いてください。インストールやログインは不要です。オフラインで遊ぶにはリポジトリの ZIP を展開し、`docs/index.html` をブラウザーで開きます。必要なデータはこのファイルに含まれます。

## 使用技術と利用条件

Three.js と @pixiv/three-vrm でモデルを表示し、VRMA で動きを付けています。肖像は起動時にモデルから生成します。星図は Canvas、粒子と空はシェーダー、紋章は SVG、効果音は Web Audio で作成しています。制作アプリとの接続は不要です。

このデモの公開に伴う独自コード・画像・3Dモデル・モーションへの追加の利用許諾はありません。第三者のライブラリとフォントには[各ライセンス](THIRD_PARTY_NOTICES.md)が適用されます。

---

## English

### Astral Voyagers

**[Play in your browser](https://tsurumakishunta.github.io/seikan-no-tabibito/)** · [Companion demo, Starlit Garden](https://tsurumakishunta.github.io/hoshifuru-niwa/)

Choose a traveler standing on a glowing star chart. Each portrait changes the outfit, hair color, pose and light on the floor. Confirm your choice to see the camera move in and the traveler's seal appear.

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

### Five variations

All five use the same 3D model of the protagonist of Komorebi Village. Koharu wears the original colors. Names and profiles are provisional.

| Traveler | Role | Seal |
| --- | --- | --- |
| Koharu | Guide of the sunlit grove | Light |
| Mio | Moonlit navigator | Moon |
| Akane | Painter of the sunset | Flower |
| Sui | Keeper of the spring breeze | Wind |
| Shion | Chronicler of the evening star | Star |

### Requirements

Open the demo in a browser with WebGL 2. No installation or account is required. To play offline, download the repository ZIP, extract it and open `docs/index.html` in your browser. It includes all runtime assets.

### Technology and usage

Three.js and @pixiv/three-vrm render the character with VRMA animations. The portraits are rendered at startup. The star chart uses Canvas, the sky and particles use shaders, the seals use SVG and Web Audio synthesizes the sound effects. The demo runs independently of the character creation software.

No additional license is granted for the original code, images, 3D model or animations. Third-party libraries and fonts retain their [respective licenses](THIRD_PARTY_NOTICES.md).
