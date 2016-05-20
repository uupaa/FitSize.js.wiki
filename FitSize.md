## Namespace

Entity of FitSize module is located in the global.WebModule.FitSize.  
If you want [publish to global namespace](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global).

> FitSize モジュールの実体は、global.WebModule.FitSize にあります。  
> [global 名前空間に直接公開](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global)する事もできます。その場合は global.FitSize でもアクセス可能になります。


## API

- [FitSize.calc](#fitsizecalc) - Screenサイズに収まる最大のコンテンツサイズを計算します


## FitSize.calc

FitSize.calc(**screenWidth**:Number, **screenHeight**:Number, **contentWidth**:Number, **contentHeight**:Number):Object - { width:UINT32, height:UINT32, ratio:Number } は、Screenサイズに収まる最大のコンテンツサイズを計算し返します。

戻り値の rario にはコンテンツの拡大/縮小倍率が格納されています。

```js
var screenWidth = 500;
var screenHeight = 600;
var contentWidth = 350;
var contentHeight = 400;

FitSize.calc(screenWidth, 
             screenHeight,
             contentWidth,
             contentHeight) // ->  { width: 500, height: 571, ratio: 1.428 }
```




