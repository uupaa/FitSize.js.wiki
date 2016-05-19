FitSize.js は、画面サイズを超えない最大のコンテンツサイズを計算する機能を提供します。

動画をフルスクリーンで再生する場合などに使います。

```js
var screenWidth = 500;
var screenHeight = 600;
var contentWidth = 350;
var contentHeight = 400;

FitSize.calc(screenWidth,  screenHeight,  contentWidth,  contentHeight) // ->  { r: 1.428, w: 500, h: 571 }
```
