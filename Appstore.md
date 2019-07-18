# アプリケーション公開

app bundlesの場合
Google Play アプリ署名の使用
https://support.google.com/googleplay/android-developer/answer/7384423

# 鍵

最近はGoogleが管理するようにできるみたい。
https://qiita.com/rkowase/items/90cdc4e8c6fc449d8276

アップロード鍵は生成する必要がある。
https://qiita.com/taki4227/items/c5685ec722a195764237

## 管理方法

gradleファイルを外出して読み込むのがベスト
他の開発者とはgradleファイルを共有すれば良いため

```gradle
signingConfigs {
    release {
        storeFile file('./release.keystore')
        storePassword 'releaseStorePassword'
        keyAlias 'releaseKeyAlias'
        keyPassword 'releaseKeyPassword'
    }
}

android {
    // ...

    apply from: 'signingConfigs/release.gradle', to: android

    buildTypes {
        release {
            signingConfig signingConfigs.release
        }
    }
}

```

# 公開

公開方法は段階的にリリースする方法が用意されている

## オープンベータ
URLを知っているユーザ

## クローズドα
登録したユーザのみ

## 内部テスト
クローズドとの違いがわからない

https://qiita.com/kusokamayarou/items/e3a1319e827bbaa78fc2


# 更新

更新チェックの既定値は以下
0: UNKNOWN
1: UPDATE_NOT_AVAILABLE
2: UPDATE_AVAILABLE
3: DEVELOPER_TRIGGERED_UPDATE_IN_PROGRESS

3 はレジュームに使用する
0のケースはどう対応するのだろう？
UPDATE_NOT_AVAILABLE
  アップデートがない
　　通常の処理

AppUpdateManager.startUpdateFlowForResult()を実行すると、更新するための画面が自動で開きます
つまりカスタマイズ不可

# 更新チェックで新しいVersionが取得できるタイミング

どうもWebで公開されているタイミングではなく
playstoreアプリが反映されたタイミングで取れるみたい。



