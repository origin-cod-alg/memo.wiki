## 問題 6.5
> ★を描画するメソッドを用いてベトナム国旗を描画せよ。

<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/2/21/Flag_of_Vietnam.svg/320px-Flag_of_Vietnam.svg.png">
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/4/43/Flag_of_Vietnam_%28construction%29.png/320px-Flag_of_Vietnam_%28construction%29.png">  
画像出典: [ベトナムの国旗 - Wikipedia](https://ja.wikipedia.org/wiki/ベトナムの国旗)

左: 図1, 右: 図2とする  

### 設問の理解
#### 使いそうなものを考える
- `fill(red, green, blue)`  
  国旗の色
- `rect(x, y, width, height)`  
  国旗の布
- 変数 `flag_x`, `flag_y`  
  国旗を表示する位置
- 変数 `w`, `h`  
  国旗の大きさ  
  図2を参考にすると、変数`a`も必要そう
- `fiveStar(r, x, y)`  
  [[問題 6.4|Processing_6.4]] で作成した`fiveStar`関数
- 変数 `star_x`, `star_y`  
  星の中心点の位置
- 変数 `r`  
  星の外接円の半径

#### 必要な処理を考える
大きく分けると、

1. 画面を設定する処理
1. 赤地を描く処理
1. 星を描く処理  

の2つの処理に分けられるはず。

##### 画面を設定する処理
1. 国旗のサイズを考えて、入りきる大きさにする

##### 赤地を描く処理
1. 色を変える  
  **要**: 赤地の正しい色
1. 赤地の位置を、`flag_x`, `flag_y`に代入する
1. 赤地のサイズを計算して、`w`, `h`に代入する
  `a` を使って相対的に出せるとよりよい
1. `rect()`, `flag_x`, `flag_y`, `w`, `h`を使って四角を描く

##### 星を描く処理
1. 色を変える  
  **要**: 星の正しい色
1. 星の位置を計算して、`star_x`, `star_y`に代入する  
  `a` を使って相対的に出せるとよりよい
1. 星の半径を計算して、`r`に代入する
1. `fiveStar()`, `r`, `star_x`, `star_y`を使って星を描く


### コードを描く
```processing
// 画面を設定する処理
void setup() {
  size(500, 500);
  smooth();
  noStroke();
}

void draw() {
  // 赤地を描く処理

  // 星を描く処理
}

// これは6.4をまるまるコピー
void fiveStar(~~) {
  // ~~
}
```

