# OBSで表示できる時計

使い方は、以下のリンクを参考にしてください。

## Sample
### Simple Clock
Simple Clock は、以下の画像のような時計を表示させることができます。

![](./simple/simple-clock.png)

[こちらのファイルをダウンロードして使ってください](./simple/simple-clock.html)

### 使い方
ダウンロードしたファイルの以下の部分の値を編集することで、カスタマイズすることができます。

- `--font-family`
  - フォントの種類を変更することができる
- `--text-color`
  - フォントの色を変更することができる
- `--hr-color`
  - 境界線の色を変更することができる

```html
:root {
  --font-family: "Hiragino Kaku Gothic StdN", sans-serif;
  --text-color: #FFFFFF;
  --hr-color: #555555;
}
```