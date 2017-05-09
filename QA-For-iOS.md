## よくある質問(Ｑ＆Ａ)

Q: 「ARC」を使わないタイプの SDK はありますか。

A: 非ARCプロジェクトにARCを有効にすることで、ARCのSDKを正しくリンクできます。
    [ARC有効の設定手順](https://github.com/geniee-ssp/Geniee-iOS-SDK/wiki/Install-iOS-SDK)  
    また、ARC有効の設定は、他の非ARCのライブラリに影響を及ばすことはありません。

---

Q: SDKに設定する`APP_ID`は、どのようなIDですか。

A: Geniee 側から発行した枠の管理用IDです。

---

Q: SDKに設定する`adSizeType`引数の種類の意味を教えて下さい。

A: 引数の種類について、[広告サイズタイプの設定](https://github.com/geniee-ssp/Geniee-iOS-SDK/wiki/Banner-Integration-For-iOS)を参照お願いします。

---

Q: 320x100サイズの広告枠が上方部にずれて掲載されています。

A: SDK の実装ソースの`adSizeType`パラメータに`GNAdSizeTypeW320H100`を設定お願いします。

---

Q: `Undefined _OBJC_CLASS_$_ASIdentifierManager`のビルドエラーがあります。

A: Xcodeプロジェクトに`AdSupport.framework`フレームワークを追加お願いします。

---

Q: SDK は、64 bitをサポートできますか。

A: はい、32 bit / 64 bit 両方ををサポートできます。

---

Q: SDK は、swift言語をサポートできますか。

A: はい、Objective-C bridging headerを使用することで、swift言語をサポートできます。

---

Q: 広告が表示されません。

A: 以下を確認していただくようお願いします。
  - SDKに配信用`APP_ID`を設定していますか。
  - `APP_ID`のゾーンにアドソースが登録されていますか。
  - 登録したアドソースの「配信状況」は、「配信中」になっていますか。
  - Debugログ出力を設定した上で、ログには、エラーが発生していますか。
  - 解決できない場合、媒体営業担当までお問い合わせお願いします。（media@geniee.co.jp）