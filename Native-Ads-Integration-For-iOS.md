## iOS ネイティブ広告の実装
ネイティブ広告では、完成した広告レイアウトを提供するのではなく、広告コンテンツ(部品)を提供することにより、オリジナルデザインで広告を配信する事ができます。タイトルや説明テキスト、アイコンなど、好きなデザインで配信する事が可能です。
広告インプレッション、広告クリックのトラッキングは、広告SDKで処理します。

## 実装準備
ネイティブ広告の実装準備は、下記スタートガイドから行ってください。  
Geniee SDK をプロジェクトにインストールする必要があります。  
[スタートガイド](https://github.com/geniee-ssp/Geniee-iOS-SDK/wiki/Install-iOS-SDK)

## クラスとプロトコル
iOS ネイティブ広告配信には、下記クラスを使用します。
- GNNativeAdRequest 非同期でネイティブ広告を取得するためのクラス
- GNNativeAd ネイティブ広告の情報を提供するためのクラス
- GNNativeAdRequestDelegate ネイティブ広告のロード結果を受け取るためのプロトコル

## ネイティブ広告の取得

0. `GNAdSDK.framework`をプロジェクトに追加します。[スタートガイド](https://github.com/geniee-ssp/Geniee-iOS-SDK/wiki/Install-iOS-SDK)

1. `GNNativeAdRequest.h`と`GNNativeAd.h`をインポートします。
    ```objc
    #import <GNAdSDK/GNNativeAdRequest.h>
    #import <GNAdSDK/GNNativeAd.h>
    ```

2. `GNNativeAdRequestDelegate`プロトコルを利用します。
    ```objc
    @interface TableViewController () <GNNativeAdRequestDelegate>
    {
    }
    ```

3. `GNNativeAdRequest`の変数を宣言します。
    ```objc
    GNNativeAdRequest *_nativeAdRequest;
    ```

4. `GNNativeAdRequest` のインスタンスを初期化します。
    ```objc
    _nativeAdRequest = [[GNNativeAdRequest sharedMenager] initWithID:@"YOUR_SSP_APP_ID"];
    ```

5. `GNNativeAdRequest`のdelegateを設定します。  
ネイティブ広告ロードイベントの結果は、delegate経由で通知されます。  
`GNNativeAdRequestDelegate`プロトコルを実装したインスタンス変数を設定します。
    ```objc
    _nativeAdRequest.delegate = self;
    ```

6. ネイティブ広告をロードします。
 - 単一広告取得する場合は下記メソッドで広告をロードして下さい

```objc
[_nativeAdRequest loadAds];
```
 - 複数広告を取得する場合は下記メソッドで広告をロードして下さい

```objc
[_nativeAdRequest multiLoadAds];
```


7. `GNNativeAdRequestDelegate`プロトコルの実装  
`GNNativeAdRequestDelegate`のコールバック関数を実装し、  
ネイティブ広告のロードイベントの結果を受け取ります。  
    ```objc
    - (void)nativeAdRequestDidReceiveAds:(NSArray*)nativeAds;
    - (void)nativeAdRequest:(GNNativeAdRequest *)request didFailToReceiveAdsWithError:(NSError *)error;
    ```
受信したネイティブ広告`GNNativeAd`は、配列の`nativeAds`引数で渡されます。  
複数ネイティブ広告の振り分け処理には、`GNNativeAd`の`zoneID`情報で行います。  
配列`nativeAds`の要素数：
    - 1個　`GNNativeAdRequest` 初期化時、APP_IDを１つ指定した場合

8. `GNNativeAdRequest` のインスタンスをリリースする際に、delegateを`nil`に設定します。
    ```objc
    - (void)dealloc
    {
        _nativeAdRequest.delegate = nil;
    }
    ```

- UITableViewControllerの実装例：
    ```objc
    #import <GNAdSDK/GNNativeAdRequest.h>
    #import <GNAdSDK/GNNativeAd.h>

    @interface TableViewController () <GNNativeAdRequestDelegate>
    {
        GNNativeAdRequest *_nativeAdRequest;
    }
    @property (nonatomic, strong) NSMutableArray *cellDataList;
    @end

    @implementation TableViewController

    - (void)viewDidLoad {
        [super viewDidLoad];

        _nativeAdRequest = [[GNNativeAdRequest shardManager] initWithID:@"YOUR_SSP_APP_ID"];
        _nativeAdRequest.delegate = self;
        [_nativeAdRequest multiLoadAds];
    }

    - (void)nativeAdRequestDidReceiveAds:(NSArray*)nativeAds
    {
        for (GNNativeAd *nativeAd in nativeAds) {
            // You can identify the GNNativeAd by using the zoneID field of GNNativeAd.
            //if ([nativeAd.zoneID isEqualToString:@"YOUR_SSP_APP_ID"]) {
            //    [_cellDataList addObject:nativeAd];
            //}
            [_cellDataList addObject:nativeAd];
        }
    }

    - (void)nativeAdRequest:(GNNativeAdRequest *)request didFailToReceiveAdsWithError:(NSError *)error
    {
        NSLog(@"TableViewController: didFailToReceiveAdsWithError : %@.", [error localizedDescription]);
    }
    ```


## ネイティブ広告のレンダリング

受信したネイティブ広告の情報に基づいて、ネイティブ広告をレンダリングします。  
- 情報データの型は、`GNNativeAd.h`クラスの定義を参照します。  
- 情報データ（NSString型）の値が未設定の場合、`nil`となります。
- 情報データ（int、double型）の値が未設定の場合、`0`となります。

    |  情報の名前       |   型   |  情報の内容               |
    |-----------------|-------|--------------------------|
    zoneID | NSString | Geniee内での枠の管理ID
    advertiser | NSString | 広告主の名前
    title | NSString | feed広告のタイトル
    description | NSString | 広告説明
    cta | NSString | call to actionの文言
    icon_aspectRatio | double | icon画像の横縦比
    icon_url | NSString | icon画像のURL
    icon_height | int | icon画像の高さ
    icon_width | int | icon画像の幅
    screenshots_aspectRatio | double | screenshot画像の横縦比
    screenshots_url | NSString | screenshot画像のURL
    screenshots_height | int | screenshot画像の高さ
    screenshots_width | int | screenshot画像の幅
    app_appName | NSString | アプリの名前
    app_appid | NSString | アプリのID(ios:数値、Android:パッケージ)
    app_rating | double | アプリの評価
    app_storeURL | NSString | アプリのストアのURL
    app_targetAge | NSString | アプリの対象年齢、ios-appでいうとrating

- UITableViewControllerの実装例：  
管理画面に下記ネイティブ広告の情報を設定した場合
    - title
    - description
    - icon image URL
    ```objc
    - (NSInteger)numberOfSectionsInTableView:(UITableView *)tableView
    {
        return 1;
    }

    - (NSInteger)tableView:(UITableView *)tableView numberOfRowsInSection:(NSInteger)section
    {
        return _cellDataList.count;
    }

    - (UITableViewCell *)tableView:(UITableView *)tableView cellForRowAtIndexPath:(NSIndexPath *)indexPath
    {
        static NSString *CellIdentifier = @"SampleDataCell";
        TableViewCell *cell = [tableView dequeueReusableCellWithIdentifier:CellIdentifier forIndexPath:indexPath];
        
        if ([[_cellDataList objectAtIndex:indexPath.row] isKindOfClass:[GNNativeAd class]]) {
            GNNativeAd *nativeAd = (GNNativeAd *)[_cellDataList objectAtIndex:indexPath.row];
            if (nativeAd != nil) {
                cell.nativeAd = nativeAd;
                cell.title.text = nativeAd.title;
                cell.description.text = nativeAd.description;
                cell.icon.image = nil;
                NSURL *url = [NSURL URLWithString:nativeAd.icon_url];
                [TableViewController requestImageWithURL:url completion:^(UIImage *image, NSError *error) {
                    if (error) return;
                    cell.icon.image = image;
                }];
                [nativeAd trackingImpressionWithView:cell];
            }
        }　else {
            // GNNativeAd以外のセルの表示処理
        }
        return cell;
    }
    ```

- UITableViewController実装例のイメージ

    ![image](images/native-ads-sample.png)

## ネイティブ広告のインプレッション報告

- ネイティブ広告がレンダリングされた時、広告のインプレッションを報告します。
- インプレッション報告済みのネイティブ広告に対して、再度報告ができません。
- 新しい広告表示には、ネイティブ広告を再取得する必要があります。

    ```objc
    [nativeAd trackingImpressionWithView:cell];
    ```

## ネイティブ広告のクリックトラッキング

- ネイティブ広告がクリックされた時、広告のランディングページを外部ブラウザで起動します。

    ```objc
    [nativeAd trackingClick:cell];
    ```

- UITableViewControllerの実装例：
    ```objc
    -(void)tableView:(UITableView *)tableView didSelectRowAtIndexPath:(NSIndexPath *)indexPath
    {
        TableViewCell *cell = (TableViewCell*)[tableView cellForRowAtIndexPath:indexPath];
        if (cell.nativeAd != nil) {
            [cell.nativeAd trackingClick:cell];
        } else {
            // GNNativeAd以外のセルのクリック処理
        }
    }
    ```

## ランディングページの画面遷移の制御

広告のランディングページは、デフォルトで外部ブラウザで起動しますが、  
`GNNativeAdRequestDelegate`のコールバック関数を実装し、  
ランディングページのURLを使ってアプリ内ブラウザで起動することが可能です。  
また、関数の戻り値によって、外部ブラウザの起動を制御します。  
- YES 外部ブラウザを起動します。
- NO 外部ブラウザを起動しません。

    ```objc
    - (BOOL)shouldStartExternalBrowserWithClick:(GNNativeAd *)nativeAd landingURL:(NSString *)landingURL;
    ```

## ネイティブ広告の再取得

- 新しい広告表示には、ネイティブ広告を再取得する必要があります。
 - 単一広告取得する場合は下記メソッドで広告をロードして下さい

```objc
[_nativeAdRequest loadAds];
```
 - 複数広告を取得する場合は下記メソッドで広告をロードして下さい

```objc
[_nativeAdRequest multiLoadAds];
```


- UITableViewControllerの実装例：
    ```objc
    - (void)scrollViewDidScroll:(UIScrollView *)scrollView
    {
         [_nativeAdRequest loadAds] or [_nativeAdRequest multiLoadAds];
    }
    ```

- `GNNativeAdRequestDelegate`のコールバック関数で取得結果を受け取ります。

    ```objc
    - (void)nativeAdRequestDidReceiveAds:(NSArray*)nativeAds;
    - (void)nativeAdRequest:(GNNativeAdRequest *)request didFailToReceiveAdsWithError:(NSError *)error;
    ```

## SwiftからiOS SDK の利用について

SwiftからiOS SDK (Objective-C) クラスを利用するには、Objective-C bridging headerと呼ばれるファイルに
ヘッダファイルのインポート文を書く必要があります。
- `<プロジェクト名>-Bridging-Header.h`ファイルをプロジェクトに追加します。
- `<プロジェクト名>-Bridging-Header.h`ファイルにインポート文を記述します。

    ```objc
    #import <GNAdSDK/GNNativeAdRequest.h>
    #import <GNAdSDK/GNNativeAd.h>
    ````
- ファイル名をプロジェクトの「Build Settings」に設定します。  
プロジェクトルートでターゲットを選択し、「Build Settings」->「Swift Compiler - Code Generattion」->「Objective-C bridging header」に　`<プロジェクト名>-Bridging-Header.h`を設定します。  
![image](images/swift-bridging.png)
