## iAd Ad Delivery

By using the iAd Adapter, you can deliver the iAd advertising from Geniee SDK.

## Set up to Install

Introduction Geniee SDK to iAD adapter

1. Install Geniee SDK  
  [Geniee SDK StartGuide](https://github.com/geniee-ssp/Geniee-iOS-SDK/wiki/Install-iOS-SDK)

2. Install Geniee SDK BannerAd  
  [Install Geniee SDK ](https://github.com/geniee-ssp/Geniee-iOS-SDK/wiki/Banner-Integration-For-iOS)

3. Setup `iAd.framework`  
  Add `iAd.framework` to Xcode

## Install iAd Ad Delivery

1. Setting Geniee Ad Source  
    Set AdSource to delivery Screen.iAd ads from the SSP dashboard.  
    Write tag information in Ad Source.  
    Input contents of Tag column：  
    ```html  
    <!--geniee_sdk_tagtype_iad-->  
    ```

3. Add GNAdMediationIAdAdapter Library  
    Add project to `libGNAdMediationIAdAdapter.a` under libAdsMediation/GNAdMediation/iAd.  
    Add link to project in accordance with this,「Build Phases」→「Link Binary With Libraries」.  

4. Select `-ObjC` to BuildSetting "Other Linker Flags"  
    Add `-ObjC` to AppTarget's BuildSetting "Other Linker Flags".
