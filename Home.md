FitSize.js は、画面サイズを超えない最大のコンテンツサイズを計算する機能を提供します。

動画をできるだけフルスクリーンに近い形に拡大した上で再生する場合に、その前段階の計算で使用します。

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
