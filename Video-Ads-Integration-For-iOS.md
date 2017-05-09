## 動画広告の実装

動画広告は、インタースティシャル広告と同様、全画面型広告、アプリの起動、動画のプレロール、ゲームのレベル読み込みなど、アプリの画面切り替え時に表示されます。

## 実装準備
動画広告の実装準備は、下記スタートガイドより、  
Geniee SDK をプロジェクトにインストール必要です。  
[スタートガイド](https://github.com/geniee-ssp/Geniee-iOS-SDK/wiki/Install-iOS-SDK)

## クラスとプロトコル
iOS 動画広告配信には、下記クラスを使用します。
- GNAdVideo 非同期で動画広告を取得、表示用クラス
- GNAdVideoDelegate インタースティシャルサイクルイベント処理用プロトコル

## 動画広告の初期化

0. `GNAdSDK.framework`をプロジェクトに追加します。[スタートガイド](https://github.com/geniee-ssp/Geniee-iOS-SDK/wiki/Install-iOS-SDK)

1. `GNAdVideo.h`をインポートします。
    ```objc
    #import <GNAdSDK/GNAdVideo.h>
    ```

2. `GNAdVideoDelegate`プロトコルを採用します。
    ```objc
    @interface MyViewController : UIViewController<GNAdVideoDelegate>
    {
    }
    ```

3. `GNAdVideo`の変数を宣言します。
    ```objc
    GNAdVideo *_videoAd;
    ```

4. `GNAdVideo` のインスタンスを初期化します。
    ```objc
    _videoAd = [[GNAdVideo alloc] initWithID:@"YOUR_SSP_APP_ID_FOR_VIDEO"];
    ```
YOUR_SSP_APP_IDは、Geniee内での枠の管理IDを設定します。

5. `GNAdVideo`のdelegateを設定します。  
動画広告処理サイクルイベントのは、delegate経由で通知されます。  
`GNAdVideoDelegate`プロトコルを採用したインスタンス変数を設定します。
    ```objc
    _videoAd.delegate = self;
    ```

6. `GNAdVideo`のrootViewControllerを設定します。
    ```objc
    _videoAd.rootViewController = self;
    ```

7. `GNAdVideo` のインスタンスをリリースする際に、delegateを`nil`に設定します。
    ```objc
    - (void)dealloc
    {
        _videoAd.delegate = nil;
    }
    ```

- MyViewControllerの実装例：
    ```objc
    // MyViewController.h

    #import <GNAdSDK/GNAdVideo.h>

    @interface MyViewController : UIViewController<GNAdVideoDelegate>
    {
       GNAdVideo *_videoAd;
    }
    @end
    ```

    ```objc
    //  MyViewController.m

    @implementation MyViewController

    - (void)viewDidLoad {
        [super viewDidLoad];

        _videoAd = [[GNAdVideo alloc] initWithID:@"YOUR_SSP_APP_ID_FOR_VIDEO"];
        _videoAd.delegate = self;
        _videoAd.rootViewController = self;
    }

    - (void)dealloc
    {
        _videoAd.delegate = nil;
    }
    @end
    ```

## 動画広告のロード

動画広告表示用タグを Ad サーバからロードします。  
GNAdVideo は、表示前にプリロードし、広告の準備が完了した適切なタイミングで使用することをおすすめします。
- ロード成功場合、delegateの`onGNAdVideoReceiveSetting`コールバック関数で通知されます。
- ロード失敗場合、delegateの`onGNAdVideoFailedToReceiveSetting`コールバック関数で通知されます。

    ```objc
    [_videoAd load];
    ```

## 動画広告の表示

動画広告を表示する準備ができたら、表示する前に準備できているかどうかを確認します。  
- 次の例では、画面遷移時に動画広告を表示します。

    ```objc
    - (void)showEventFunc
    {
        if ([_videoAd isReady]) {
            [_videoAd show:self];
        }
    }
    ```

    - パラメータ`self`：カレント画面のViewControllerの変数

## 動画広告の更新

新しい動画広告の表示には、広告を再度ロードしてから表示する必要があります。

## 代替インタースティシャル広告の設定

- 動画広告の在庫がない、取得失敗時、代替インタースティシャル広告を表示できます。  
- 代替インタースティシャル広告の設定には、インタースティシャル広告枠の管理IDを設定します。

    ```objc
    [_videoAd setAlternativeInterstitialAppID:@"YOUR_SSP_APP_ID_FOR_INTERSTITIAL"];
    ```

## GNAdVideoDelegateプロトコル

- `GNAdVideoDelegate`のコールバック関数実装し、広告処理サイクルイベントを受け取ります。

    ```objc
    @protocol GNAdVideoDelegate <NSObject>

    @required

    /// 広告データの読み込みが完了した時に送られます。
    - (void)onGNAdVideoReceiveSetting;

    @optional

    /// ネットワークエラー等の原因で広告の読み込みに失敗した時に送られます。
    - (void)onGNAdVideoFailedToReceiveSetting;

    /// 動画広告画面が閉じられる直後に送られます。
    - (void)onGNAdVideoClose;

    /// 管理画面より、広告画面に設置したボタンがタップされ、
    /// 代替インタースティシャル広告画面が閉じられる直後に送られます。
    /// タップされたボタンの番号は、`nButtonIndex`パラメータで通知されます。
    - (void)onGNAdVideoButtonClick:(NSUInteger)nButtonIndex;

    @end
    ```

## SwiftからiOS SDK の利用について

SwiftからiOS SDK (Objective-C) クラスを利用するには、Objective-C bridging headerと呼ばれるファイルに
ヘッダファイルのインポート文を書くことで可能です。
- `<プロジェクト名>-Bridging-Header.h`ファイルをプロジェクトに追加します。
- `<プロジェクト名>-Bridging-Header.h`ファイルにインポート文を記述します。

    ```objc
    #import <GNAdSDK/GNAdVideo.h>
    ````
- ファイル名をプロジェクトの「Build Settings」に設定します。  
設定には、プロジェクトルートでターゲットを選択し、「Build Settings」->「Swift Compiler - Code Generattion」->「Objective-C bridging header」に　`<プロジェクト名>-Bridging-Header.h`を設定します。  
![image](images/swift-bridging.png)