## 問題 5.16
> 変数を用いて直径 100 画素の円に内接する★型を 5 個横に並べて描画せよ。

### 設問の理解
#### 使いそうなものを考える

- `ellipse(x, y, d, d)`  
  星を内接させる円
- 変数 `d`  
  円の直径
- `beginShape`, `endShape`  
  vertexで点を指定して図形を書くため
- `vertex(x, y)`  
  点を指定して図形を書くため
- 変数 `x`, `y`  
  星の位置
- `sin(rad)`, `cos(rad)`  
  星を書くのに必要なため
- 変数 `r`  
  角度を保存しておくため

#### 必要な処理を考える
大きく分けると、

1. 円を書く
1. 星を描く
1. 5つ描く

の3つの処理に分けられるはずです。

##### 円を描く処理
円の中心を`center`とします。  
以下のようになるはずです。

```processing
smooth();
noStroke();

// 円を描く処理
ellipse(center, center, d, d);
```

円が描けていれば、円を描く処理は完成です。

##### 星を描く
星の中心点(`center`)からの距離で描くことにしました。  
星の頂点を、上のものから描く順番に1~5と番号を付けます。  
各点を`x`, `y`で表すと、以下のようになります。  

1. `center`, `center + d/2*sin(radians(-90))`  
  = `center + d/2*cos(radians(0*144-90))`, `center + d/2*sin(radians(0*144-90))`
1. `center + d/2*cos(radians(144-90))`, `center + d/2*sin(radians(144-90))`  
  = `center + d/2*cos(radians(1*144-90))`, `center + d/2*sin(radians(1*144-90))`
1. `center + d/2*cos(radians(2*144-90))`, `center + d/2*sin(radians(2*144-90))`
1. `center + d/2*cos(radians(3*144-90))`, `center + d/2*sin(radians(3*144-90))`
1. `center + d/2*cos(radians(4*144-90))`, `center + d/2*sin(radians(4*144-90))`

1~5をよく見ると、三角関数の引数が `radians(i*144-90)` の形式になっていることが分かります。  
なので、`for`と変数`r`を使って省略することができます。  
そして、出た `x`, `y` を `vertex(x, y)`とすれば星が描けるはずです。  
以下のようになると思います。実行してみてください。

```processing
smooth();
noStroke();

// 星の中心点
int center = d/2;
// 星を描く処理
beginShape();
  for(int i=0; i<5; ++i) {
    float r = radians(i * 144 - 90);
    float x = center + d/2*cos(r);
    float y = center + d/2*sin(r);
    vertex(x, y);
  }
endShape();
```

星が描けたら、星を描く処理は完成です。

##### 5個描く
単純にやってみましょう。  
ただ、このままだと円と星の色が同じなので`fill()`を挟みます。  
円と星を5個横並びで書くので、`size()`も指定しておきます。  
以下のようになるはずです。実行してみてください。

```processing
size(500, 100);
smooth();
noStroke();

int d = 100;
for(int j = 0; j<5; ++j) {
  // 星の中心点
  fill(100);
  // 円を描く処理
  fill(0, 255, 255);
  // 星を書く処理
}
```

おかしなことに、円も星は一つしか表示されません...  
なぜかというと、全ての円と星が同じ位置に書かれてしまっているからです。  
今度は、`j`を使って円の位置と星の位置を変更するようにします。

```processing
size(500, 100);
smooth();
noStroke();

int d = 100;
for(int j = 0; j<5; ++j) {
  // 星の中心点
  int center = d/2;
  // 円と星中心点の間の距離
  int interval = j*d;

  fill(100);
  // 円を描く処理
  ellipse(center + interval, center, d, d);

  fill(0, 255, 255);
  // 星を書く処理
  beginShape();
    for(int i=0; i<5; ++i) {
      float r = radians(i * 144 - 90);
      float x = center + d/2*cos(r) + interval;
      float y = center + d/2*sin(r);
      vertex(x, y);
    }
  endShape();
}
```

これで完成です。