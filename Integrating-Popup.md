# Popup Integration
This document describes the detail process of integrating the Hotmob Popup Ads into your Website.

# Preview
<img src="https://github.com/hotmobmobile/hotmob-js-sdk/blob/master/assets/popup.png" width="40%"/>

# Prerequisites
* Integrated Hotmob JavaScript SDK into your website. Click [Here](Base-Integrating-Hotmob-JavaScript-SDK) if you have not to do the base integration.
* Please contact Hotmob to obtain corresponding `Ad Code` and `Div Id` for your integration.

# Tag Definition and Display
After Integrated JavaScript SDK [base integration](Base-Integrating-Hotmob-JavaScript-SDK),  import the below JavaScript in HTML `<head>` Tag at the top of HTML file.

```html
<head>
	<!-- hotmob -->
	<script type='text/javascript'>
	hotmob_tag.cmd.push(function() {
		hotmob_tag.define('ad_code_provided_by_hot_mob', [[320, 460],[320,320]] ,'popup','div-hotmob-ad-provide_by_hot_mob-0');	
	});
	</script>
	<script type='text/javascript'>
	hotmob_tag.cmd.push(function() { 
		hotmob_tag.display('div-hotmob-ad-provide_by_hot_mob-0'); 
	});	
	</script>
</head>
```

If you do not have a `Ad Code` and `Div Id`, please contact Hotmob to obtain suitable ad code.
The `'ad_code_provided_by_hot_mob'` and `'div-hotmob-ad-provide_by_hot_mob-0'` will be different with this sample.

### `hotmob_tag.define(string adCode,Int[] sizeArrays,string adFormatType,string divID)`
When this function call, SDK will start definition of The Popup.
* `'ad_code_provided_by_hot_mob'` 
 - is an `Ad Code`, the definition of connection with Hotmob Ads services.
* `[[320, 460],[320,320]]` 
 - is the definition of which size of popups are accepted.
* `'popup'` 
 - is the definition of which format will be calling. The other two are [Banner](Integrating-Banner) and [Bottom Banner](Integrating-Bottom-Banner)
* `'div-hotmob-ad-provide_by_hot_mob-0'` 
 - is a `Div Id`, the definition of the popup element position in your Website.

### `hotmob_tag.display(string divID)`
When this function call, SDK will start the Request and Draw The Popup

# SDK Flow
![SDK_Base_Flow_Diagram](http://download.hot-mob.com/SDK%20Base%20Flow%20Diagram.png)

# Definition of Callback Features

* [defineBeforeAdShowCallback(function)](#definebeforeadshowcallbackfunction) - This function will be called before send ads request.

* [defineAfterAdShowCallback(function)](#defineafteradshowcallbackfunction) - This function will be called when there is a popup ads data returns.

* [defineOnNoAdCallback(function)](#defineonnoadcallbackfunction) - This function will be called when there is no popup ads data returns.

* [defineOnAdCloseCallback(function)](#defineonadclosecallbackfunction) - This function will be called when user click close button of the popup.

# Definition of Additional Features

* [isSmartBanner(boolean bool,Int width)](#issmartbannerboolean-boolint-width) - set the Popup type between [Fix Popup and Smart Popup](Fix-vs-Smart-vs-Responsive-Banners). [Example](http://wap.hotmobserver.com/javascript_v4_0/example_git/mobile/popup/html/hm_javascript_4_0_html_dynamic_popup.html)

* [setSmartBannerMaxWidth(Int width)](#setsmartbannermaxwidthint-width) - set Popup Maximum Size for Smart Resize. [Example](http://wap.hotmobserver.com/javascript_v4_0/example_git/mobile/popup/features/hm_javascript_4_0_320x320_smart_with_maxwidth.html)

* [stopAllBannerWhenPopupShow(boolean bool)](#stopallbannerwhenpopupshowboolean-bool) - set all Banner stop when popup show. [Example](http://wap.hotmobserver.com/javascript_v4_0/example_git/mobile/popup/features/hm_javascript_4_0_320x460_stopBanner.html)

* [setBackGroundOpacity(Int opacity)](#setbackgroundopacityint-opacity) - set Popup Background Opacity.

* [setBackGroundColor(string color)](#setbackgroundcolorstring-color) - set Popup Background Color.

* [setZIndex(Int zIndex)](#setzindexint-zindex) - set z-index layer for the Popup. 

* [setColdFreq(Int times)](#setcoldfreqint-times) - set Cold Down Frequency by number of visit times. [Example](http://wap.hotmobserver.com/javascript_v4_0/example_git/mobile/popup/features/hm_javascript_4_0_320x460_coldfreq.html)

* [setColdTimeSeconds(Int seconds)](#setcoldtimesecondsint-seconds) - set Cold Down Frequency by seconds. [Example](http://wap.hotmobserver.com/javascript_v4_0/example_git/mobile/popup/features/hm_javascript_4_0_320x460_coldtimesecond.html)

* [stopPopupStyleClassInjection(boolean bool)](#stoppopupstyleclassinjectionboolean-bool) - set to not inject Style class on website `<body>` when popup show.

* [setStopCallingOnOSs(String[] deviceOSs)](#setstopcallingonossstring-deviceoss) - set the Ads Calling Stop on different Device OS

[setStopCallingOnBrowsers(String[] browsers)](#setstopcallingonbrowsersstring-browsers) - set the Ads Calling Stop on different Browser

## Callback Features

### `defineBeforeAdShowCallback(function)`

```html
<script type='text/javascript'>
hotmob_tag.cmd.push(function() {
        hotmob_tag.define('ad_code_provided_by_hot_mob', [[320, 460],[320,320]] ,'popup','div-hotmob-ad-provide_by_hot_mob-0');
        hotmob_tag.callback.defineBeforeAdShowCallback(function(popup){ 
            console.log(popup);
            /** callback function **/
        });
});
</script>
```

### `defineAfterAdShowCallback(function)`

```html
<script type='text/javascript'>
hotmob_tag.cmd.push(function() {
        hotmob_tag.define('ad_code_provided_by_hot_mob', [[320, 460],[320,320]] ,'popup','div-hotmob-ad-provide_by_hot_mob-0');
        hotmob_tag.callback.defineAfterAdShowCallback(function(popup){ 
            console.log(popup);
            /** callback function **/
        });
});
</script>
```

### `defineOnNoAdCallback(function)`

```html
<script type='text/javascript'>
hotmob_tag.cmd.push(function() {
        hotmob_tag.define('ad_code_provided_by_hot_mob', [[320, 460],[320,320]] ,'popup','div-hotmob-ad-provide_by_hot_mob-0');
        hotmob_tag.callback.defineOnNoAdCallback(function(popup){ 
            console.log(popup);
            /** callback function **/
        });
});
</script>
```

### `defineOnAdCloseCallback(function)`

```html
<script type='text/javascript'>
hotmob_tag.cmd.push(function() {
        hotmob_tag.define('ad_code_provided_by_hot_mob', [[320, 460],[320,320]] ,'popup','div-hotmob-ad-provide_by_hot_mob-0');
        hotmob_tag.callback.defineOnAdCloseCallback(function(popup){ 
            console.log(popup);
            /** callback function **/
        });
});
</script>
```

## Additional Features

### `isSmartBanner(boolean bool,Int width)`
- set `false` will be change the Popup to [Fix Popup](Fix-vs-Smart-vs-Responsive-Banners). The default is `true` and it is [Smart Popup](Fix-vs-Smart-vs-Responsive-Banners).

[Fix Popup](Fix-vs-Smart-vs-Responsive-Banners) :
```html
<script type='text/javascript'>
hotmob_tag.cmd.push(function() {
        hotmob_tag.define('ad_code_provided_by_hot_mob', [[320, 460],[320,320]] ,'popup','div-hotmob-ad-provide_by_hot_mob-0');
        hotmob_tag.features.isSmartBanner(false); // Fix Popup
});
</script>
```

[Fix Popup](Fix-vs-Smart-vs-Responsive-Banners) With Standard Size :
```html
<script type='text/javascript'>
hotmob_tag.cmd.push(function() {
        hotmob_tag.define('ad_code_provided_by_hot_mob', [[320, 460],[320,320]] ,'popup','div-hotmob-ad-provide_by_hot_mob-0');
        hotmob_tag.features.isSmartBanner(false,300); // Fix Popup With Standard Width
});
</script>
```

[Smart Popup](Fix-vs-Smart-vs-Responsive-Banners) (Default):
```html
<script type='text/javascript'>
hotmob_tag.cmd.push(function() {
        hotmob_tag.define('ad_code_provided_by_hot_mob', [[320, 460],[320,320]] ,'popup','div-hotmob-ad-provide_by_hot_mob-0');
        hotmob_tag.features.isSmartBanner(true); // Smart Popup
});
</script>
```

### `setSmartBannerMaxWidth(Int width)`
- set Popup Maximum Scale Size for Smart Resize.

```html
<script type='text/javascript'>
hotmob_tag.cmd.push(function() {
        hotmob_tag.define('ad_code_provided_by_hot_mob', [[320, 460],[320,320]] ,'popup','div-hotmob-ad-provide_by_hot_mob-0');
        hotmob_tag.features.isSmartBanner(true); // Smart Popup
        hotmob_tag.features.setSmartBannerMaxWidth(500); // Smart Popup Maximum Width
});
</script>
```

### `stopAllBannerWhenPopupShow(boolean bool)`
- set all Banner stop when popup show. Default is `true`.

```html
<script type='text/javascript'>
hotmob_tag.cmd.push(function() {
        hotmob_tag.define('ad_code_provided_by_hot_mob', [[320, 460],[320,320]] ,'popup','div-hotmob-ad-provide_by_hot_mob-0');
        hotmob_tag.features.isSmartBanner(true); // Smart Popup
        hotmob_tag.features.stopAllBannerWhenPopupShow(true); // Smart Popup Maximum Width
});
</script>
```

### `setBackGroundOpacity(Int opacity)`
- from `0` to `1` , default is `1` .

```html
<script type='text/javascript'>
hotmob_tag.cmd.push(function() {
        hotmob_tag.define('ad_code_provided_by_hot_mob', [[320, 460],[320,320]] ,'popup','div-hotmob-ad-provide_by_hot_mob-0');
        hotmob_tag.features.setBackGroundOpacity(0.8); // Popup Opacity
});
</script>
```

### `setBackGroundColor(string color)` 
- accept Hex Color Code `'#ffffff'` , `'rgba(255,255,255,0)'` , default setting is `'transpresents'` .

```html
<script type='text/javascript'>
hotmob_tag.cmd.push(function() {
        hotmob_tag.define('ad_code_provided_by_hot_mob', [[320, 460],[320,320]] ,'popup','div-hotmob-ad-provide_by_hot_mob-0');
        hotmob_tag.features.setBackGroundColor('#ffffff'); // Popup background color
});
</script>
```

### `setZIndex(Int zIndex)` 
- Default setting is following [IAB standard](http://www.iab.com/guidelines/z-index-guidelines/) .

```html
<script type='text/javascript'>
hotmob_tag.cmd.push(function() {
        hotmob_tag.define('ad_code_provided_by_hot_mob', [[320, 460],[320,320]] ,'popup','div-hotmob-ad-provide_by_hot_mob-0');
        hotmob_tag.features.setZIndex(6000000); // Popup Z-index
});
</script>
```

### `setColdFreq(Int times)` 
- set Cold Down Frequency by number of visit times. if set 3 , there will be show on first time. After that, the popup would not calling any request on next 3 times visit on the same website.

```html
<script type='text/javascript'>
hotmob_tag.cmd.push(function() {
        hotmob_tag.define('ad_code_provided_by_hot_mob', [[320, 460],[320,320]] ,'popup','div-hotmob-ad-provide_by_hot_mob-0');
        hotmob_tag.features.setColdFreq(3); // Popup set Cold Frequency by number of visit times
});
</script>
```

### `setColdTimeSeconds(Int seconds)` 
- set Cold Down Frequency by seconds. if set 60 , there will be show on first time. After that, the popup would not calling any request on next 1 minutes.

```html
<script type='text/javascript'>
hotmob_tag.cmd.push(function() {
        hotmob_tag.define('ad_code_provided_by_hot_mob', [[320, 460],[320,320]] ,'popup','div-hotmob-ad-provide_by_hot_mob-0');
        hotmob_tag.features.setColdTimeSeconds(60); // Popup set Cold Frequency  by seconds
});
</script>
```

### `stopPopupStyleClassInjection(boolean bool)` 
- set to not inject Style class on website `<body>` when popup show , default is false.

```html
<script type='text/javascript'>
hotmob_tag.cmd.push(function() {
        hotmob_tag.define('ad_code_provided_by_hot_mob', [[320, 460],[320,320]] ,'popup','div-hotmob-ad-provide_by_hot_mob-0');
        hotmob_tag.features.stopPopupStyleClassInjection(true); // Popup set Stop Style Class Injection
});
</script>
```

### `setStopCallingOnOSs(String[] deviceOSs)` 
- set the Ads Calling Stop on different Device OS, Allow `android,blackberry,ios,opera,iemobile,windows,macos,unix,linux,other`

```html
<script type='text/javascript'>
hotmob_tag.cmd.push(function() {
        hotmob_tag.define('ad_code_provided_by_hot_mob', [[320, 460],[320,320]] ,'popup','div-hotmob-ad-provide_by_hot_mob-0');
        hotmob_tag.features.setStopCallingOnOSs(['android','windows']); //android,blackberry,ios,opera,iemobile,windows,macos,unix,linux,other
});
</script>
```

### `setStopCallingOnBrowsers(String[] browsers)` 
- set the Ads Calling Stop on different Browsers, Allow `chrome, safari, firefox, opera, facebook, wechat, ie, dolphin, android (Android Browser)`

```html
<script type='text/javascript'>
hotmob_tag.cmd.push(function() {
        hotmob_tag.define('ad_code_provided_by_hot_mob', [[320, 50],[320,100]] ,'banner','div-hotmob-ad-provide_by_hot_mob-0');
        hotmob_tag.features.setStopCallingOnBrowsers(['chrome','firefox'])	//chrome, safari, firefox, opera, facebook, wechat, ie, dolphin, android(Android Browser)
});
</script>
```