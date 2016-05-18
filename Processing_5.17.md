## 問題 5.17
> while 文を用いて図に示すような、横方向に色相、縦方向に彩度が変化する円を描画せよ。  
> 円は縦、横25個ずつ描画すること。

### 設問の理解
#### 使いそうなものを考える

- `while`( 繰り返し条件 )  
  正答の必須条件  
  また、平面に処理をするため、縦横に処理を分けて考えた方が分かりやすいので、2つ繰り返しを書くことにする
- `colorMode`(mode, max)  
  Processingの標準の色の指定方法はRGBモードなので、HSBモードにする必要があるため  
  HSB: H(Hue 色相) S(Saturation 彩度) B(Brightness 明度)  
- `fill`(hue, saturation, brightness)  
  色を変更する必要があるため
- 変数 `hue`, `sauration`  
  色相と彩度を変化させる必要があるため
- 変数 `num`  
  円の数に指定があるため
- `ellipse`(x, y, d, d)
  円を表示する必要があるため  
- 変数 `x`, `y`, `interval`, `d`  
  `ellipse`を使うので、円の位置(`x`,`y`)、円と円の間の距離(`interval`)、円の直径(`d`)を設定する必要があるため


### コードを考える

#### 一部の変数名を変更しています。  
```
i -> saturation
j -> hue
```

#### 画面の設定
ここの説明は省略します。
```processing
size(400, 400);
background(255);
smooth();
noStroke();
```

#### 問題からわかる、初期設定
```processing
// 円の数(縦横同じ)
int num = 25;

// 色の指定方法をHSBモードに変更
// num: H, S, B の各要素の最大値は 25 の意味
// Hの最大値 * Sの最大値 = 25 * 25 で、円の色全てを表示できる(Bは固定値にする)
colorMode(HSB, num);

// 円と円の間の距離(400 / 25 = 16)
int interval = width / num;

// 円の直径(16 * 0.9 = 14.4 -> 14)
int d = int(interval * 0.9);
```

#### 縦向きの処理
縦向きと横向きの処理があるため、横向きの処理についてはここでは省略しています。(下に書いてる)

```processing
// 彩度の初期値を設定
int saturation = 0;

// 円を表示する縦の位置を設定(一番左の行)
int y = interval / 2;

// ((高さ + 半径) < 画面の縦幅) の間、{}の中身を実行...
// 結局: 行数分(25回)繰り返す
while( (y + (d/2)) < height ) {

  // ...
  // 横向きの処理
  // ...

  // 円の縦の位置をinterval分 下に移動
  y += interval;
  // 彩度を 1変える
  saturation++;
}
```

#### 横向きの処理
縦向きの処理の中に書く。

```processing
  // 色相の初期値
  int hue = 0;

  // 円を表示する横の位置を設定(一番上の行)
  int x = interval / 2;

  // ((高さ + 半径) < 画面の横幅) の間、{}の中身を実行...
  // 結局: 縦向きの処理と同じで、列数分(25回)繰り返す
  while( (x + (d/2)) < width ) {

    // 色を指定
    // 25: colorModeで設定した最大値のこと
    fill(hue, saturation, 25);

    // x, y が左上の頂点の、辺の長さ d の正方形に内接する円を描く
    ellipse(x, y, d, d);

    // 横の位置をinterval分 右に移動
    x += interval;

    // 色相を 1変える
    hue++;
  }
```

