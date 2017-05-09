## iAd広告の配信

iAd Adapterを使用することで、Geniee SDK から iAd 広告を配信することができます。

## 実装準備

iAd Adapter 導入に必要な SDK の導入は次の通りです。

1. Geniee SDK の導入  
  [Geniee SDK スタートガイド](https://github.com/geniee-ssp/Geniee-iOS-SDK/wiki/Install-iOS-SDK)

2. Geniee SDK バナー広告の実装  
  [Geniee SDK バナー広告の実装](https://github.com/geniee-ssp/Geniee-iOS-SDK/wiki/Banner-Integration-For-iOS)

3. `iAd.framework`の導入  
  Xcode プロジェクトに `iAd.framework` の追加

## iAd広告配信の実装

1. Geniee のAd Source の作成

    Geniee管理画面より、iAd 広告配信用の Ad Source を作成します。  
    Ad Source に Tag の情報を設定します。  
    Tag 欄の入力内容：
    ```html
    <!--geniee_sdk_tagtype_iad-->
    ```

3. GNAdMediationIAdAdapterライブラリの追加

    libAdsMediation/GNAdMediation/iAd下の `libGNAdMediationIAdAdapter.a` をプロジェクトに追加します。  
    追加には、プロジェクトの「Build Phases」→「Link Binary With Libraries」にリンク追加します。

4. ビルド設定の「Other Linker Flags」に `-ObjC` の指定

    アプリのターゲットのビルド設定にある「Other Linker Flags」に `-ObjC` を追加します。
