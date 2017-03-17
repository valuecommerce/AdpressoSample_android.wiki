Gradleで組み込む方法
======
- 外部リポジトリに下記URLを指定する
  ```
  repositories {
    maven {
      url 'https://valuecommerce.github.io/Adpresso_repository/'
    }
  }
  ```
- 依存関係に下記を追加する(X.X.Xの部分はバージョンを指定します)
  ```
  compile 'com.valuecommerce.android:android-sdk:X.X.X'
  ```
