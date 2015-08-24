##概要
canvasタグの使い勝手を良くするためにスクロールというオブジェクトに置き換えてます

***

## makeScroll()【canvasタグを生成 & スクロールを登録】
`makeScroll(string スクロール名, bool 表示フラグ(VIEWMUTIの拡大が適応));`
```
makeScroll('screen', true); //最終的に表示されるcanvas(VIEWMULTIが適応された形)
makeScroll('view', false); //bgとspriteを合成
makeScroll('bg1', false); //背景用1
makeScroll('bg2', false); //背景用2
makeScroll('sprite', false); //スプライト貼り付け用
```
**最低でも'screen'と'view'は必須です。**  
makeScroll()はCanvasScrollオブジェクトを生成しcanvasScrollBundleに登録されます。  


***

## scrollByName()【スクロールを取得】
`CanvasScroll scrollByName(string スクロール名)`
```
var scr = scrollByName('screen');
```
scrollByName()はCanvasScrollオブジェクトをcanvasScrollBundleから取得します。  

***

##  CanvasScroll.clear()【指定色で指定範囲をクリア】
`CanvasScroll.clear(Array 色:RGBA, Rect 範囲)`
```
//白で左上に16*16pxの範囲でクリア
scrollByName('screen').clear([255, 255, 255, 255], makeRect(0, 0, 16, 16));

//黒で全体をクリア
scrollByName('screen').clear([0, 0, 0, 255]);

//透明色で全体をクリア(nullを指定)
scrollByName('screen').clear();
```


***

##  CanvasScroll.dtawTo()【スクロールを合成】
`CanvasScroll.dtawTo(CanvasScroll 合成先スクロール, x 位置, y 位置)`
```
//bg1をviewのx:32,y:16の位置に合成
scrollByName('bg1').drawTo(scrollByName('view'), 32, 16);
```

