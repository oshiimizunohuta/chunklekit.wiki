## makeScroll()【canvasタグを生成】
```
makeScroll('screen', true); //最終的に表示されるcanvas(VIEWMULTIが適応された形)
makeScroll('view', false); //bgとspriteを合成
makeScroll('bg1', false); //背景用1
makeScroll('bg2', false); //背景用2
makeScroll('sprite', false); //スプライト貼り付け用
```

makeScroll()はCanvasScrollオブジェクトを生成しcanvasScrollBundleに登録されます。  
`makeScroll(string スクロール名 bool 表示フラグ(VIEWMUTIの拡大が適応));`


## scrollByName()【canvasを取得】
```
var scr = scrollByName('screen');
```
scrollByName()はCanvasScrollオブジェクトをcanvasScrollBundleから取得します。  
`scrollByName(string スクロール名)`

##  CanvasScroll.clear()【canvasの内容を指定色でクリア】
```

```
