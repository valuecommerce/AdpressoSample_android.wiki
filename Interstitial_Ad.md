インタステーシャル広告を表示する場合
----------------

- インタースティシャル広告を設置する場合、アプリケーションに下記のようなコードを追加してください。
  ```java
  /* 以下の xxx の部分には、管理画面より取得したPublisherIDを入れ替えてください。*/
  AdpressoInterstitialAd interstitialAd = new AdpressoInterstitialAd(this, "xxx");
  /* 追加されたリスナにインターフェース「InterstitialAdListener」を実装する必要です。 */
  interstitialAd.addRequestListener(this);

  interstitialAd.show();
  ```

- インタースティシャル広告を設置する場合、`AndroidManifest.xml`に表示用`Activity`の宣言が必要です。
  ```xml
  <activity android:name="com.valuecommerce.android.AdpressoInterstitialAdActivity"
            android:theme="@android:style/Theme.Translucent"
            android:configChanges="orientation">
  </activity>
  ```
