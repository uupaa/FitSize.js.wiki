FitSize.js は、画面サイズを超えない最大のコンテンツサイズを計算する機能を提供します。

動画をできるだけフルスクリーンに近い形に拡大して再生する場合に、FitSize.calc を使ってサイズを計算できます。

```js
var screenWidth = 500;
var screenHeight = 600;
var contentWidth = 350;
var contentHeight = 400;

FitSize.calc(screenWidth, 
             screenHeight,
             contentWidth,
             contentHeight) // ->  { r: 1.428, w: 500, h: 571 }
```

戻り値は Object です。 r には ratio (拡大/縮小率) が、 w と h には、スクリーンに収まる形に拡大/縮小した幅と高さが格納されています。