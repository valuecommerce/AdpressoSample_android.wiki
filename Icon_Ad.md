アイコン広告を表示する場合
----------------

- アイコン広告を設置する場合、アプリケーションに下記のようなコードを追加してください。
  最大６つまでの`AdpressoIconView`を`AdpressoIconAdSet`に追加してください。
  ```java
  /* 以下の xxx の部分には、管理画面より取得したPublisherIDを入れ替えてください。*/
  AdpressoIconAdSet iconSet = new AdpressoIconAdSet(this, "xxx");
  /* 追加されたリスナにインターフェース「IconAdListener」を実装する必要です。 */
  iconSet.addRequestListener(this);

  AdpressoIconView iconAdView1 = new AdpressoIconView(this);
  //アイコンの下にテキストを表示したい場合、下記のようにsetLayoutParamsしてください。
  iconAdView1.setLayoutParams(new LinearLayout.LayoutParams(AdpressoIconView.getTextIconWidth(this),
                                                            AdpressoIconView.getTextIconHeight(this)));
  //普通のアイコンを表示する場合、下記のようにlayoutparamを指定してください。
  clientView.addView(iconAdView1, new LinearLayout.LayoutParams(
                          LinearLayout.LayoutParams.WRAP_CONTENT,
                          LinearLayout.LayoutParams.WRAP_CONTENT));
  /* Viewはlayoutに定義される場合 */
  AdpressoIconView iconAdView2 = (AdpressoIconView) findViewById(R.id.iconAdView2);

  iconSet.add(iconAdView1);
  iconSet.add(iconAdView2);
  iconSet.load();
  ```       
  上記のiconAdView2のlayoutを下記のように設定してください。
```xml
        <!-- テキストアイコンを表示したくない場合、heightを 57dp に設定してください -->
        <com.valuecommerce.android.AdpressoIconView
                android:id="@+id/iconAdView2"
                android:layout_width="57dp"
                android:layout_height="75dp"
                android:layout_marginLeft="10dp"
                android:gravity="left" >
            </com.valuecommerce.android.AdpressoIconView>
```
  **Note:** テキストアイコンのサイズは 57dp x 75dpで, 普通のアイコン広告は 57dp x 57dp です。
