Welcome to the web-iot-team-h wiki!

# スマート田んぼ

## 目的

- スマートフォンから田んぼ育成（ゲーム）アプリを操作
- 実際のスマート田んぼポッドに対して、水やり、光の調整、肥料やりなどを行える
- カメラや各種センサーの値をクラウドへ
- スマートフォンから田んぼ育成（ゲーム）アプリから、実際の写真や、温度、気温、湿度などを確認できる

## 解決する課題

- 茨城の農業を救う
- 若者に農業を知ってもらう（身近に）

## 機能概要

- スマートフォンから田んぼ育成（ゲーム）アプリを操作
- 実際のスマート田んぼポッドに対して、水やり、光の調整、肥料やりなどを行える
- カメラや各種センサーの値をクラウドへ
- スマートフォンから田んぼ育成（ゲーム）アプリから、実際の写真や、温度、気温、湿度などを確認できる

- ドライバポンチ絵
![](https://lh4.googleusercontent.com/P8Ak616TOZmdZtz8h45SU51Lv0Vw2M5mh1-PjGVbn0Z_DwHx-9mWDFbS-BaUb0A2ohDeCZjR3GJYjtFUPnE6=w1108-h901-rw)

## 買い物リスト

- 光センサ
- 湿度センサ（サスティ）
- カメラモジュール
- ポンプ
- プラントのケースとか、、
- 稲！ｗみたいな
- タンク（水を貯めておくもの）

## 購入検討
#### <入力>
- 光センサ : https://www.switch-science.com/catalog/1174/
- サスティー(土中水分計) : http://丈犹.跳.jp
- カメラ : https://jp.rs-online.com/web/p/video-modules/9132664/

#### <出力>
ラズパイ(DC3.3VまたはDC5V出力)でポンプ(AC100V)とLED(DC12V)の駆動について、SSR(AC100VのON/OFFを5Vで制御)と昇圧(DV5V→DC12V変換)がありそうなので仕様確認・検討します。
- SSR : http://akizukidenshi.com/catalog/g/gK-06009/
- [昇圧](https://www.digikey.jp/product-detail/ja/dfrobot/DFR0123/1738-1144-ND/6588566?utm_adgroup=&mkwid=sgWx8sFFC&pcrid=258987230362&pkw=&pmt=&pdv=c&productid=6588566&&gclid=EAIaIQobChMI7KGEorXu3wIVWwwrCh0uOgopEAQYASABEgJB6_D_BwE)
- LEDドライバ : https://www.switch-science.com/catalog/2378/

- ポンプ : https://item.rakuten.co.jp/chanet/12667/
- LED : http://akizukidenshi.com/catalog/c/ctapeled/  
    http://akizukidenshi.com/catalog/g/gM-04293/


***
追記
ポンプについて、DC12Vの水中ポンプを使用して水やりを実現している記事がありました。
https://qiita.com/yamato225/items/1dd71a6662aa2e684311

使用している部品は下記です。
- 水中ポンプ DC12V
https://www.amazon.co.jp/gp/product/B008OPKSC8/

- ACアダプタ
https://www.amazon.co.jp/gp/product/B077P769L7

- リレーモジュール
https://www.amazon.co.jp/gp/product/B00L11KL10
***

#### <その他、ケースなど>
- 鉢(参考イメージ？) :   
   https://item.rakuten.co.jp/angers/143470/  

![](https://image.rakuten.co.jp/angers/cabinet/sim0145/143470-01.jpg)
   http://hokusetsu-shop.com/?pid=130014321  

![](http://img21.shop-pro.jp/PA01410/178/product/130014321.jpg?cmsp_timestamp=20180402152815)

   https://shop.asyck.co.jp/products/detail/11  
- マイク : https://www.switch-science.com/catalog/1700/
(音の有無判断など？)
- カメラケース : http://丈狂.跳.jp
- その他回路のケースは？ : 100均アクリル板加工？

## 製作関連情報
#### <LED>
吉井さんが見つけていただいたLEDについて、秋月電子のサイトではArduino用のドライバが掲載されていましたが、
ドライバの作成元を追っていくとRaspberri pi用のドライバもありました。（pythonですが汗）
https://learn.adafruit.com/neopixels-on-raspberry-pi
https://github.com/adafruit/Adafruit_CircuitPython_NeoPixel

#### <ポンプ>
ポンプ側の電源端子がおそらくACアダプタ用の丸いやつとおもわれるため、
リレーと接続するために切断して加工する必要があります。
加工時の参考として、ACアダプタのケーブル内の構造がわかるページを載せておきます。
https://jyn.jp/acadapter-plug-replace/

