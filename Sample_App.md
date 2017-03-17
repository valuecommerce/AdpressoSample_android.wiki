サンプルアプリ動作方法
=======

- このリポジトリを clone します。
- AndroidStudioでcloneしたディレクトリを開いてください
- **Gradleのバージョンアップを促すウィンドウが表示された場合は同意してアップデートしてください**
- PublisherIdの設定
  - bannner

    com/valuecommerce/adpresso/sample/BannerAdsActivity.java

    ```java
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_banner_ads);
        AdpressoView adView = (AdpressoView) findViewById(R.id.adView);
        // この値を管理画面から取得したものに変えてください
        adView.setPublisherID("XXXXXXX");
    }
    ```
  - icon

    com/valuecommerce/adpresso/sample/IconAdActivity.java

    ```java
    public void addIconAdsByLayout() {

       AdpressoIconView adView1 = (AdpressoIconView) findViewById(R.id.iconAdView1);
       AdpressoIconView adView2 = (AdpressoIconView) findViewById(R.id.iconAdView2);
       // この値を管理画面から取得したものに変えてください
       AdpressoIconAdSet set = new AdpressoIconAdSet(this, "XXXXXXX");
       set.addRequestListener(this);
       set.add(adView1);
       set.add(adView2);
       set.load();
   }
    ```
  - interstisial

    com/valuecommerce/adpresso/sample/AdlantisSample.java

    ```java
    // この値を管理画面から取得したものに変えてください
    AdpressoInterstitialAd ad = new AdpressoInterstitialAd(this, "XXXXXXX");
    ad.addRequestListener(listener);
    ad.show();
    ```
