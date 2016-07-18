Xamarin.Forms.Maps と比較して、追加された機能等について解説します。特に記載がない限り、Android / iOS のみの対応です。

## 目次

* 追加機能
    * [Polyline, Polygon, Circle のサポート(v1.1.0より)](https://github.com/amay077/Xamarin.Forms.GoogleMaps/wiki/Xamarin.Forms.Maps-%E3%81%A8%E3%81%AE%E6%AF%94%E8%BC%83#polyline-polygon-circle-%E3%81%AE%E3%82%B5%E3%83%9D%E3%83%BC%E3%83%88v110%E3%82%88%E3%82%8A)
    * [Pin の選択状態をプログラムから設定／取得(v1.0.0より)](https://github.com/amay077/Xamarin.Forms.GoogleMaps/wiki/Xamarin.Forms.Maps-%E3%81%A8%E3%81%AE%E6%AF%94%E8%BC%83#pin-%E3%81%AE%E9%81%B8%E6%8A%9E%E7%8A%B6%E6%85%8B%E3%82%92%E3%83%97%E3%83%AD%E3%82%B0%E3%83%A9%E3%83%A0%E3%81%8B%E3%82%89%E8%A8%AD%E5%AE%9A%E5%8F%96%E5%BE%97v100%E3%82%88%E3%82%8A)
    * [Pin の選択イベント(v1.2.0より)](https://github.com/amay077/Xamarin.Forms.GoogleMaps/wiki/Xamarin.Forms.Maps-%E3%81%A8%E3%81%AE%E6%AF%94%E8%BC%83#pin-%E3%81%AE%E9%81%B8%E6%8A%9E%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88v120%E3%82%88%E3%82%8A)
    * [Pin のカスタム画像(v1.4.0より)]
    * [カスタムタイルのサポート(v1.3.0より)](https://github.com/amay077/Xamarin.Forms.GoogleMaps/wiki/Xamarin.Forms.Maps-%E3%81%A8%E3%81%AE%E6%AF%94%E8%BC%83#%E3%82%AB%E3%82%B9%E3%82%BF%E3%83%A0%E3%82%BF%E3%82%A4%E3%83%AB%E3%81%AE%E3%82%B5%E3%83%9D%E3%83%BC%E3%83%88v130%E3%82%88%E3%82%8A)

* 変更機能
    * [``Map.MoveToRegion`` の引数に ``bool animate`` を追加(v1.1.0より)（Android / iOS / UWP 対応）](https://github.com/amay077/Xamarin.Forms.GoogleMaps/wiki/Xamarin.Forms.Maps-%E3%81%A8%E3%81%AE%E6%AF%94%E8%BC%83#mapmovetoregion-%E3%81%AE%E5%BC%95%E6%95%B0%E3%81%AB-bool-animate-%E3%82%92%E8%BF%BD%E5%8A%A0v110%E3%82%88%E3%82%8Aandroid--ios--uwp-%E5%AF%BE%E5%BF%9C)

* 削除機能
    * なし

----

## 追加された機能

### Polyline, Polygon, Circle のサポート(v1.1.0より)

共通のインターフェースで、ポリライン・ポリゴン・円を追加できます。

![Polyline, Polygon, Circle supports](image001.png)

例えば、ポリラインの追加は以下のように行います。

```
// map as Xamarin.Forms.GoogleMaps.Map

var polyline = new Polyline();
polyline.Positions.Add(new Position(40.77d, -73.93d));
polyline.Positions.Add(new Position(40.81d, -73.91d));
polyline.Positions.Add(new Position(40.83d, -73.87d));

polyline.StrokeColor = Color.Blue;
polyline.StrokeWidth = 5f;
polyline.Tag = "POLYLINE"; // Can set any object

polyline.IsClickable = true;
polyline.Clicked += (s, e) => 
{
    // handle click polyline
};

map.Polylines.Add(polyline);
```

ラインの削除は、以下のように行います。

```
map.Polylines.Remove(polyline);
```

ポリラインとポリゴンは、 ``IsClickable`` を ``true`` に設定すると ``Clicked`` イベントを受け取ることができます。

円には、 ``IsClickable`` プロパティと ``Clicked`` イベントはありません。これは、 Android ネイティブの Google Maps API がサポートしていないためです。

詳しくは、サンプルプログラム − [XFGoogleMapSample](https://github.com/amay077/Xamarin.Forms.GoogleMaps/tree/master/XFGoogleMapSample) の [``ShapesPage.xaml.cs``](https://github.com/amay077/Xamarin.Forms.GoogleMaps/tree/master/XFGoogleMapSample/XFGoogleMapSample/ShapesPage.xaml.cs) を参考にしてください。

#### 制限事項

* v1.1.0 では、``Pin``, ``Polyline``, ``Polygon``, ``Circle`` の各プロパティのバインディングはサポートしていません。 

### Pin の選択状態をプログラムから設定／取得(v1.0.0より)

``Map.SelectedPin`` に表示済みの ``Pin`` を設定すると、そのピンを選択状態とし、情報ウィンドウ(InfoWindow)を表示します。
``Map.SelectedPin``に ``null`` を設定すると、選択状態を解除し、情報ウィンドウ(InfoWindow)を閉じます。

詳しくは、サンプルプログラム − [XFGoogleMapSample](https://github.com/amay077/Xamarin.Forms.GoogleMaps/tree/master/XFGoogleMapSample) の [``PinsPage.xaml.cs``](https://github.com/amay077/Xamarin.Forms.GoogleMaps/tree/master/XFGoogleMapSample/XFGoogleMapSample/PinsPage.xaml.cs) を参考にしてください。

### Pin の選択イベント(v1.2.0より)

ピンが選択された時に、 ``Map.SelectedPinChanged`` が発生するようになりました。

地図上のピンのタップまたは ``Map.SelectedPin`` への設定でこのイベントが発生します。
選択が解除された場合は ``SelectedPinChangedEventArgs.SelectedPin`` が ``null`` になります。

```
map.SelectedPinChanged += (object sender, SelectedPinChangedEventArgs e) =>
{
    labelStatus.Text = $"SelectedPin changed - {e?.SelectedPin?.Label ?? "nothing"}";
}
```

### [Pin のカスタム画像(v1.4.0より)]

マーカーの画像をカスタマイズする事ができるようになりました。

プラットフォーム固有の画像リソースを、マーカー画像として使用するには、以下のようにします。

```csharp
pin.Icon = BitmapDescriptorFactory.FromBundle("image01.png");
```

``image01.png`` は、 Android には Assets に "Android Asset" として、 iOS には "BundleResource" として用意しておく必要があります。

他には、 Stream をマーカーとして使用する ``BitmapDescriptorFactory.FromStream``、既定のマーカーの色を変更する ``BitmapDescriptorFactory.DefaultMarker`` があります。

詳しくは、サンプルプログラム − [XFGoogleMapSample](https://github.com/amay077/Xamarin.Forms.GoogleMaps/tree/master/XFGoogleMapSample) の [``TilesPage.xaml.cs``](https://github.com/amay077/Xamarin.Forms.GoogleMaps/tree/master/XFGoogleMapSample/XFGoogleMapSample/CustomPinsPage.xaml.cs) を参考にしてください。

### カスタムタイルのサポート(v1.3.0より)

``Map.TileLayers`` に ``TileLayer`` オブジェクトを追加すると、Googleマップ以外の背景地図を表示できます。

![Custom tile supports](image002.png)

例えば、[地理院地図](http://maps.gsi.go.jp/development/ichiran.html) の背景地図を使用するには、以下のようにします。

```
var tileLayer = TileLayer.FromTileUri((int x, int y, int zoom) => 
    new Uri($"https://cyberjapandata.gsi.go.jp/xyz/std/{zoom}/{x}/{y}.png")
);
map.TileLayers.Add(tileLayer);
```

地図タイルのURLではなく、画像そのものを返したい場合は ``TileLayer.FromSyncImage`` または ``TileLayer.FromAsyncImage`` を使用します。

詳しくは、サンプルプログラム − [XFGoogleMapSample](https://github.com/amay077/Xamarin.Forms.GoogleMaps/tree/master/XFGoogleMapSample) の [``TilesPage.xaml.cs``](https://github.com/amay077/Xamarin.Forms.GoogleMaps/tree/master/XFGoogleMapSample/XFGoogleMapSample/TilesPage.xaml.cs) を参考にしてください。

## 変更された機能

### ``Map.MoveToRegion`` の引数に ``bool animate`` を追加(v1.1.0より)（Android / iOS / UWP 対応）

``animate`` を ``true`` に設定すると、移動時にアニメーションします。 ``false`` を設定するとアニメーションせずに即座に移動します。この引数は省略可能であり、省略時は ``true`` になります。

## 削除された機能

* なし（v1.1.0 現在）