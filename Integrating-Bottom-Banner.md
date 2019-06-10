# Bottom Banner Integration
This document describes the detail process of integrating the Hotmob Banner Ads into your Website.

# Preview
<img src="https://github.com/hotmobmobile/hotmob-js-sdk/blob/master/assets/bottomBanner.png" width="40%"/>

# Prerequisites
* Integrated Hotmob JavaScript SDK into your website. Click [Here](Base-Integrating-Hotmob-JavaScript-SDK) if you have not to do the base integration.
* Please contact Hotmob to obtain corresponding `Ad Code` and `Div Id` for your integration.

# Tag Definition and Display
After Integrated JavaScript SDK [base integration](Base-Integrating-Hotmob-JavaScript-SDK),  import the below JavaScript in HTML `<head>` Tag at the top of HTML file.

```html
<head>
	<script type='text/javascript'>
	hotmob_tag.cmd.push(function() {
		hotmob_tag.define('ad_code_provided_by_hot_mob', [[320, 50],[320,100]] ,'bottomBanner','div-hotmob-ad-provide_by_hot_mob-0');	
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
When this function call, SDK will start definition of The bottomBanner.
 * `'ad_code_provided_by_hot_mob'` 
  - is an `Ad Code`, the definition of connection with Hotmob Ads services.
 * `[[320, 50],[320,100]]` 
  - is the definition of which size of Bottom Banners are accepted.
 * `'bottomBanner'` 
  - is the definition of which format will be calling. The other two are [Banner](Integrating-Banner) and [Popup](Integrating-Popup)
 * `'div-hotmob-ad-provide_by_hot_mob-0'` 
  - is a `Div Id`, the definition of the Bottom Banner element position in your Website.

### `hotmob_tag.display(string divID)`
When this function call, SDK will start the Request and Draw The Bottom Banner

# SDK Flow
![SDK_Base_Flow_Diagram](http://download.hot-mob.com/SDK%20Base%20Flow%20Diagram.png)

# Definition of Callback Features

[defineBeforeAdShowCallback(function)](#definebeforeadshowcallbackfunction) - This function will be called before send ads request.

[defineAfterAdShowCallback(function)](#defineafteradshowcallbackfunction) - This function will be called when there is a Bottom Banner ads data returns.

[defineOnNoAdCallback(function)](#defineonnoadcallbackfunction) - This function will be called when there is no Bottom Banner ads data returns.

# Definition of Additional Features

[isSmartBanner(boolean bool,Int width)](#issmartbannerboolean-boolint-width) - set the Bottom Banner type between [Fix Banner and Smart Banner](Fix-vs-Smart-vs-Responsive-Banners#fix-banner). 

[setSmartBannerMaxWidth(Int width)](#setsmartbannermaxwidthint-width) - set Bottom Banner Maximum Size for Smart Resize. [Example](http://wap.hotmobserver.com/javascript_v4_0/example_git/mobile/bottombanner/image/hm_javascript_4_0_image_dynamic.html)

[setZIndex(Int zIndex)](#setzindexint-zindex) - set z-index layer for the Bottom Banner. 

[setColdFreq(Int times)](#setcoldfreqint-times) - set Cold Down Frequency by number of visit times.

[setColdTimeSeconds(Int seconds)](#setcoldtimesecondsint-seconds) - set Cold Down Frequency by seconds.

[setStopCallingOnOSs(String[] deviceOSs)](#setstopcallingonossstring-deviceoss) - set the Ads Calling Stop on different Device OS

[setStopCallingOnBrowsers(String[] browsers)](#setstopcallingonbrowsersstring-browsers) - set the Ads Calling Stop on different Browser

## Callback Features


### `defineBeforeAdShowCallback(function)`

```html
<script type='text/javascript'>
hotmob_tag.cmd.push(function() {
        hotmob_tag.define('ad_code_provided_by_hot_mob', [[320, 50],[320,100]] ,'banner','div-hotmob-ad-provide_by_hot_mob-0');
        hotmob_tag.callback.defineBeforeAdShowCallback(function(banner){ 
            console.log(banner);
            /** callback function **/
        });
});
</script>
```

### `defineAfterAdShowCallback(function)`

```html
<script type='text/javascript'>
hotmob_tag.cmd.push(function() {
        hotmob_tag.define('ad_code_provided_by_hot_mob', [[320, 50],[320,100]] ,'banner','div-hotmob-ad-provide_by_hot_mob-0');
        hotmob_tag.callback.defineAfterAdShowCallback(function(banner){ 
            console.log(banner);
            /** callback function **/
        });
});
</script>
```

### `defineOnNoAdCallback(function)`

```html
<script type='text/javascript'>
hotmob_tag.cmd.push(function() {
        hotmob_tag.define('ad_code_provided_by_hot_mob', [[320, 50],[320,100]] ,'banner','div-hotmob-ad-provide_by_hot_mob-0');
        hotmob_tag.callback.defineOnNoAdCallback(function(banner){ 
            console.log(banner);
            /** callback function **/
        });
});
</script>
```

## Additional Features

### `isSmartBanner(boolean bool,Int width)`
- set `false` will be change the Banner to [Fix Banner](Fix-vs-Smart-vs-Responsive-Banners#fix-banner). The default is `true` and it is [Smart Banner](Fix-vs-Smart-vs-Responsive-Banners#smart-banner).

[Fix Banner](Fix-vs-Smart-vs-Responsive-Banners#fix-banner) :
```html
<script type='text/javascript'>
hotmob_tag.cmd.push(function() {
        hotmob_tag.define('ad_code_provided_by_hot_mob', [[320, 50],[320,100]] ,'banner','div-hotmob-ad-provide_by_hot_mob-0');
        hotmob_tag.features.isSmartBanner(false); // Fix Banner
});
</script>
```

[Fix Banner](Fix-vs-Smart-vs-Responsive-Banners#fix-banner) With Standard Size :
```html
<script type='text/javascript'>
hotmob_tag.cmd.push(function() {
        hotmob_tag.define('ad_code_provided_by_hot_mob', [[320, 50],[320,100]] ,'banner','div-hotmob-ad-provide_by_hot_mob-0');
        hotmob_tag.features.isSmartBanner(false,300); // Fix Banner With Standard Width
});
</script>
```

[Smart Banner](Fix-vs-Smart-vs-Responsive-Banners#smart-banner) (Default):
```html
<script type='text/javascript'>
hotmob_tag.cmd.push(function() {
        hotmob_tag.define('ad_code_provided_by_hot_mob', [[320, 50],[320,100]] ,'banner','div-hotmob-ad-provide_by_hot_mob-0');
        hotmob_tag.features.isSmartBanner(true); // Smart Banner
});
</script>
```

### `setSmartBannerMaxWidth(Int width)`
- set Banner Maximum Scale Size for Smart Resize.

```html
<script type='text/javascript'>
hotmob_tag.cmd.push(function() {
        hotmob_tag.define('ad_code_provided_by_hot_mob', [[320, 50],[320,100]] ,'banner','div-hotmob-ad-provide_by_hot_mob-0');
        hotmob_tag.features.isSmartBanner(true); // Smart Banner
        hotmob_tag.features.setSmartBannerMaxWidth(500); // Smart Banner Maximum Width
});
</script>
```


### `setZIndex(Int zIndex)` 
- Default setting is following [IAB standard](http://www.iab.com/guidelines/z-index-guidelines/) .

```html
<script type='text/javascript'>
hotmob_tag.cmd.push(function() {
        hotmob_tag.define('ad_code_provided_by_hot_mob', [[320, 50],[320,100]] ,'banner','div-hotmob-ad-provide_by_hot_mob-0');
        hotmob_tag.features.setZIndex(6000000); // Banner Z-index
});
</script>
```

### `setColdFreq(Int times)` 
- set Cold Down Frequency by number of visit times. if set 3 , there will be show on first time. After that, the banner would not calling any request on next 3 times visit on the same website.

```html
<script type='text/javascript'>
hotmob_tag.cmd.push(function() {
        hotmob_tag.define('ad_code_provided_by_hot_mob', [[320, 50],[320,100]] ,'banner','div-hotmob-ad-provide_by_hot_mob-0');
        hotmob_tag.features.setColdFreq(3); // Banner set Cold Frequency by number of visit times
});
</script>
```

### `setColdTimeSeconds(Int seconds)` 
- set Cold Down Frequency by seconds. if set 60 , there will be show on first time. After that, the banner would not calling any request on next 1 minutes.

```html
<script type='text/javascript'>
hotmob_tag.cmd.push(function() {
        hotmob_tag.define('ad_code_provided_by_hot_mob', [[320, 50],[320,100]] ,'bottombanner','div-hotmob-ad-provide_by_hot_mob-0');
        hotmob_tag.features.setColdTimeSeconds(60); // Banner set Cold Frequency  by seconds
});
</script>
```

### `setStopCallingOnOSs(String[] deviceOSs)` 
- set the Ads Calling Stop on different Device OS, Allow `android,blackberry,ios,opera,iemobile,windows,macos,unix,linux,other`

```html
<script type='text/javascript'>
hotmob_tag.cmd.push(function() {
        hotmob_tag.define('ad_code_provided_by_hot_mob', [[320, 50],[320,100]] ,'bottombanner','div-hotmob-ad-provide_by_hot_mob-0');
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