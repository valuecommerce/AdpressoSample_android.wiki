バナー広告
======


バナー広告を表示する場合
------------------
- バナー広告を設置する場合、アプリケーションに、以下のコードで`AdpressoView`を追加して下さい。
  ```java
  AdpressoView adView = new AdpressoView(this);
  /*
   * 以下の xxx の部分には、管理画面より取得したPublisherIDを入れ替えてください。
   * (ApplicationManifest.xmlで事前に定義した場合は不要です)
   */
  adView.setPublisherID("xxx");
  clientView.addView(adView, new LinearLayout.LayoutParams(
  LinearLayout.LayoutParams.FILL_PARENT, AdlantisUtils.adHeightPixels(this)));
  ```

- もしくはlayout.xmlを用い、以下のように広告を表示したいところで `com.valuecommerce.android.AdpressoView` を配置します。
  ```xml
  <com.valuecommerce.android.AdpressoView
      android:id="@+id/adView"
      android:layout_width="fill_parent"
      android:layout_height="50dp"
  />
  ```

  この場合下記のようにonCreateの中に対応するAdpressoViewのpublisher idを設定してください。
  ```java
  AdpressoView adView = (AdpressoView) findViewById(R.id.adView);
  adView.setPublisherID("xxx");// replace xxx with your PublisherID
  ```
