## Native Ads Integration For iOS
- In the native advertising, SDK is providing advertising content ( parts ), rather than to provide a compleated ad layout.
- Therefore it is possible to delivery to advertisment in the original design, whatever you want to title, description text, icons etc.
- Ads SDK processes Ad impressions , Ad clicks of tracking.

## Preparation
Preparation Integration for Native Ads, please look at [Install iOS SDK] below :

[Install iOS SDK](https://github.com/geniee-ssp/Geniee-iOS-SDK/wiki/Install-iOS-SDK-english)

## Class and Protocol
Class for iOS Native Ad
- GNNativeAdRequest : Class to Request Native Ad with asynchronous
- GNNativeAd : Class to provide information of Native Ad
- GNNativeAdRequestDelegate : Protocol to receive loading event of Native Ad

## Request Native Ad

0. Add `GNAdSDK.framework` to your project.  
[Install iOS SDK](https://github.com/geniee-ssp/Geniee-iOS-SDK/wiki/Install-iOS-SDK-english)

1. Import `GNNativeAdRequest.h`, `GNNativeAd.h`
    ```objc
    #import <GNAdSDK/GNNativeAdRequest.h>
    #import <GNAdSDK/GNNativeAd.h>
    ```

2. Use `GNNativeAdRequestDelegate` Protocol
    ```objc
    @interface TableViewController () <GNNativeAdRequestDelegate>
    {
    }
    ```

3. Declare `GNNativeAdRequest` variable
    ```objc
    GNNativeAdRequest *_nativeAdRequest;
    ```

4. Initialize `GNNativeAdRequest` instance
    ```objc
    _nativeAdRequest = [[GNNativeAdRequest sharedManager] initWithID:@"YOUR_SSP_APP_ID"];
    ```

5. Set up `GNNativeAdRequest` delegate
Notice result of native ad loading event through the delegate.
Set the instance of `GNNativeAdRequestDelegate` to this delegate.
    ```objc
    _nativeAdRequest.delegate = self;
    ```

6. Load Native Ad
 - single Ad.
    ```objc
    [_nativeAdRequest loadAds];
    ```
 - multi Ad.
    ```objc
    [_nativeAdRequest multiLoadAds];
    ````

7. Implement `GNNativeAdRequestDelegate` Protocol
Implement callback function of `GNNativeAdRequestDelegate` to receive the result of native ad loading event.
    ```objc
    - (void)nativeAdRequestDidReceiveAds:(NSArray*)nativeAds;
    - (void)nativeAdRequest:(GNNativeAdRequest *)request didFailToReceiveAdsWithError:(NSError *)error;
    ```
Received native ads is return by an array of `GNNativeAd` arguments.
You can use the `zoneID` field of `GNNativeAd` to determine which ad has been received.
The number of elements in the array `GNNativeAd` :
    - one : Set up one APP_ID when Initialize `GNNativeAdRequest`

8. Set up delegate to nil, when instance of `GNNativeAdRequest` is released.
    ```objc
    - (void)dealloc
    {
        _nativeAdRequest.delegate = nil;
    }
    ```

- e.g Implementation of UITableViewController :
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

        _nativeAdRequest = [[GNNativeAdRequest sharedManager] initWithID:@"YOUR_SSP_APP_ID"];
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

## Rendering Native Ad

You need to render Native Ad based on information of received data
- The type of information data reffer to `GNNativeAd.h` class
- If the information data (NSString type) is not set , it will be `nil`
- If the information data (int, double type) is not set , it will be `0`

    |  Name       |   Type   |  Data               |
    |-----------------|-------|--------------------------|
    zoneID | NSString | ID for zone in Geniee
    advertiser | NSString | Name of client
    title | NSString | Title of feed advertisement
    description | NSString | description of advertisment
    cta | NSString | text for call to action
    icon_aspectRatio | double | Aspect ratio of icon image
    icon_url | NSString | URL of icon image
    icon_height | int | heigh of icon
    icon_width | int | width of icon
    screenshots_aspectRatio | double | aspect ratio of screenshot
    screenshots_url | NSString | URL of screenshot image
    screenshots_height | int | heigh of screenshot image
    screenshots_width | int | width of screenshot image
    app_appName | NSString | Name of app
    app_appid | NSString | App ID(ios:number、Android:package)
    app_rating | double | Evaluation of App
    app_storeURL | NSString | URL of app store
    app_targetAge | NSString | Target age of app (e.g:ios App:rating)

- e.g.:Implementation of UITableViewController :
When Setting is information of native ad in dashboard below :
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
            // The other cell rendering (not GNNativeAd)
        }
        return cell;
    }
    ```

- Image of UITableViewController

    ![image](images/native-ads-sample.png)

## Impression report for Native Ad

- You need to report the imoression of advertisment When the Native Ad is rendered.
- It is not possible to report for imoression reported again.
- You need to request Native Ad again to display new advertismsent.

    ```objc
    [nativeAd trackingImpressionWithView:cell];
    ```

## Click tracking for Native Ad

- When the native ad is clicked, it will start the landing page of advertising in an external browser.

    ```objc
    [nativeAd trackingClick];
    ```

- e.g.: implementation of UITableViewController
    ```objc
    -(void)tableView:(UITableView *)tableView didSelectRowAtIndexPath:(NSIndexPath *)indexPath
    {
        TableViewCell *cell = (TableViewCell*)[tableView cellForRowAtIndexPath:indexPath];
        if (cell.nativeAd != nil) {
            [cell.nativeAd trackingClick];
        } else {
            // The other cell rendering (not GNNativeAd)
        }
    }
    ```

## Control screen transition of the landing page

Landing page of ads start in an external browser by default.
It is possible to start in apps browser, when the callback function of `GNNativeAdRequestDelegate` is implemented
And it is also possible to control the activation of an external browser by the returning function.
- YES : It will start an external browser.
- NO : It will not start the external browser.

    ```objc
    - (BOOL)shouldStartExternalBrowserWithClick:(GNNativeAd *)nativeAd landingURL:(NSString *)landingURL;
    ```

## Re-request Native Ad

- It is neccesary to re-request native ads to display new advertismsent.
   - single Ad.
    ```objc
    [_nativeAdRequest loadAds];
    ```
  - multi Ad.
    ```objc
    [_nativeAdRequest multiLoadAds];
    ````

- e.g.: UITableViewController
    ```objc
    - (void)scrollViewDidScroll:(UIScrollView *)scrollView
    {
        [_nativeAdRequest loadAds]; or [_nativeAdRequest multiLoadAds];
    }
    ```

- It receive the result by callback of `GNNativeAdRequestDelegate`

    ```objc
    - (void)nativeAdRequestDidReceiveAds:(NSArray*)nativeAds;
    - (void)nativeAdRequest:(GNNativeAdRequest *)request didFailToReceiveAdsWithError:(NSError *)error;
    ```

## Integration Ads SDK in Swift

It is neccesary to write an import statetment in header files to Objective-C bridging header file,
when it utilized iOS SDK (Objective-C) class from Swift.
- Add `<name of project>-Bridging-Header.h` file to project.
- Add import in `<name of project>-Bridging-Header.h` file.

    ```objc
    #import <GNAdSDK/GNNativeAdRequest.h>
    #import <GNAdSDK/GNNativeAd.h>
    ````
- Set file name to [Build Settings] in project
Choose the target and set the `<name of Project>-Bridging-Header.h` to [Build Settings]->[Swift Compiler]->[Code Generattion]->[Objective-C bridging header]
![image](images/swift-bridging.png)