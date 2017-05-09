## インタースティシャル広告の実装

インタースティシャル広告は、リッチ HTML5 等の全画面型広告、アプリの起動、動画のプレロール、ゲームのレベル読み込みなど、アプリの画面切り替え時に表示されます。

## 実装準備
インタースティシャル広告の実装準備は、下記スタートガイドより、  
Geniee SDK をプロジェクトにインストール必要です。  
[スタートガイド](https://github.com/geniee-ssp/Geniee-iOS-SDK/wiki/Install-iOS-SDK)

## クラスとプロトコル
iOS インタースティシャル広告配信には、下記クラスを使用します。
- GNInterstitial 非同期でインタースティシャル広告を取得、表示用クラス
- GNInterstitialDelegate インタースティシャルサイクルイベント処理用プロトコル

## インタースティシャル広告の初期化

0. `GNAdSDK.framework`をプロジェクトに追加します。[スタートガイド](https://github.com/geniee-ssp/Geniee-iOS-SDK/wiki/Install-iOS-SDK)

1. `GNInterstitial.h`をインポートします。
    ```objc
    #import <GNAdSDK/GNInterstitial.h>
    ```

2. `GNInterstitialDelegate`プロトコルを採用します。
    ```objc
    @interface MyViewController : UIViewController<GNInterstitialDelegate>
    {
    }
    ```

3. `GNInterstitial`の変数を宣言します。
    ```objc
    GNInterstitial *_interstitial;
    ```

4. `GNInterstitial` のインスタンスを初期化します。
    ```objc
    _interstitial = [[GNInterstitial alloc] initWithID:@"YOUR_SSP_APP_ID"];
    ```
YOUR_SSP_APP_IDは、Geniee内での枠の管理IDを設定します。

5. `GNInterstitial`のdelegateを設定します。  
インタースティシャル広告処理サイクルイベントのは、delegate経由で通知されます。  
`GNInterstitialDelegate`プロトコルを採用したインスタンス変数を設定します。
    ```objc
    _interstitial.delegate = self;
    ```

6. `GNInterstitial`のrootViewControllerを設定します。
    ```objc
    _interstitial.rootViewController = self;
    ```

7. `GNInterstitial` のインスタンスをリリースする際に、delegateを`nil`に設定します。
    ```objc
    - (void)dealloc
    {
        _interstitial.delegate = nil;
    }
    ```

- MyViewControllerの実装例：
    ```objc
    // MyViewController.h

    #import <GNAdSDK/GNInterstitial.h>

    @interface MyViewController : UIViewController<GNInterstitialDelegate>
    {
       GNInterstitial *_interstitial;
    }
    @end
    ```

    ```objc
    //  MyViewController.m

    @implementation MyViewController

    - (void)viewDidLoad {
        [super viewDidLoad];

        _interstitial = [[GNInterstitial alloc] initWithID:@"YOUR_SSP_APP_ID"];
        _interstitial.delegate = self;
        _interstitial.rootViewController = self;
    }

    - (void)dealloc
    {
        _interstitial.delegate = nil;
    }
    @end
    ```

## インタースティシャル広告のサイズ

300x250 の広告サイズを対応しています。


## インタースティシャル広告のロード

インタースティシャル広告表示用タグを Ad サーバからロードします。  
GNInterstitial は、表示前にプリロードし、広告の準備が完了した適切なタイミングで使用することをおすすめします。
- ロード成功場合、delegateの`onReceiveSetting`コールバック関数で通知されます。
- ロード失敗場合、delegateの`onFailedToReceiveSetting`コールバック関数で通知されます。

    ```objc
    [_interstitial load];
    ```

## インタースティシャル広告の表示

インタースティシャルを表示する準備ができたら、表示する前に準備できているかどうかを確認します。  
- 次の例では、画面遷移時にインタースティシャルを表示します。

    ```objc
    - (void)showEventFunc
    {
        if (_interstitial.isReady) {
            [_interstitial show:self];
        }
    }
    ```

    - パラメータ`self`：カレント画面のViewControllerの変数

## インタースティシャル広告の背景透過
- 管理画面より、広告の背景透過度を設定します。
- 背景透過度を設定しでも透過しない場合、広告表示前に以下コードを追加します。
    ```objc
    UIViewController *rootViewController = [UIApplication sharedApplication].delegate.window.rootViewController;
    rootViewController.modalPresentationStyle = UIModalPresentationCurrentContext;
    
    [_interstitial show:self];
    ```

## インタースティシャル広告の更新

新しいインタースティシャル広告の表示には、広告を再度ロードしてから表示する必要があります。

## GNInterstitialDelegateプロトコル

- `GNInterstitialDelegate`のコールバック関数実装し、広告処理サイクルイベントを受け取ります。

    ```objc
    @protocol GNInterstitialDelegate <NSObject>

    @required

    /// 広告データの読み込みが完了した時に送られます。
    - (void)onReceiveSetting;

    @optional

    /// ネットワークエラー等の原因で広告の読み込みに失敗した時に送られます。
    - (void)onFailedToReceiveSetting;

    /// インタースティシャル広告画面が閉じられる直後に送られます。
    - (void)onClose;

    /// 管理画面より、広告画面に設置したボタンがタップされ、
    /// インタースティシャル広告画面が閉じられる直後に送られます。
    /// タップされたボタンの番号は、`nButtonIndex`パラメータで通知されます。
    - (void)onButtonClick:(NSUInteger)nButtonIndex;

    @end
    ```

## SwiftからiOS SDK の利用について

SwiftからiOS SDK (Objective-C) クラスを利用するには、Objective-C bridging headerと呼ばれるファイルに
ヘッダファイルのインポート文を書くことで可能です。
- `<プロジェクト名>-Bridging-Header.h`ファイルをプロジェクトに追加します。
- `<プロジェクト名>-Bridging-Header.h`ファイルにインポート文を記述します。

    ```objc
    #import <GNAdSDK/GNInterstitial.h>
    ````
- ファイル名をプロジェクトの「Build Settings」に設定します。  
設定には、プロジェクトルートでターゲットを選択し、「Build Settings」->「Swift Compiler - Code Generattion」->「Objective-C bridging header」に　`<プロジェクト名>-Bridging-Header.h`を設定します。  
![image](images/swift-bridging.png)