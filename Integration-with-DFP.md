# Banner Integration
This document describes the detail process of integrating the Hotmob Banner Ads with DFP into your Website.

# Prerequisites
* Integrated Hotmob JavaScript SDK into your website. Click [Here](Base-Integrating-Hotmob-JavaScript-SDK) if you have not to do the base integration.

* Integrated JavaScript Code which generated on DFP for your Ad Unit. Click [Here](https://support.google.com/dfp_sb/answer/1638622?hl=en) to know more Google Publisher Tag
```html
<head>
<script async='async' src='https://www.googletagservices.com/tag/js/gpt.js'></script>
<script>
  var googletag = googletag || {};
  googletag.cmd = googletag.cmd || [];
</script>
<script>
  googletag.cmd.push(function() {
    googletag.defineSlot('/xxxxxx/xxxxxxxx', [300, 250], 'div-gpt-ad-XXXXXXXXXX-0').addService(googletag.pubads());
    googletag.pubads().enableSingleRequest();
    googletag.enableServices();
  });
</script>
</head>
```

* Prepare Definition and Display code of Hotmob Banner. Which mostly generate by Hotmob Backend System. Click [Here](Integrating-Banner#tag-definition-and-display) if you have not to do the Banner integration.

* Please contact Hotmob to obtain corresponding `Ad Code` and `Div Id` for your integration.

# Supported Waterflow
![Waterflow](https://lh6.ggpht.com/zAdgE02CH1b8ol2nxSvthSjWtYVAU6328c-uuU63JJlSYDg-5E0_36PKEpAP51KFOsY2DD0=w660-h625)

# Request Hotmob Ads by DFP
### Create Order, Line Item and Creative
1. Create Order and finish detail
![order-add](https://github.com/hotmobmobile/hotmob-js-sdk/blob/master/assets/dfp/order-add.jpg)
![order-set](https://github.com/hotmobmobile/hotmob-js-sdk/blob/master/assets/dfp/order-set.jpg)


2. Create Line Item in your Order
![line-item-add](https://github.com/hotmobmobile/hotmob-js-sdk/blob/master/assets/dfp/line-item-add.jpg)


3. Set Inventory sizes, which should follow line item of your site or provided the size by Hotmob.
4. Set Type and Goal % of remaining impressions, Shall only set to Network or Sponsorship, depends on another line item on your site. 
5. Set Start time and End time, We suggest start immediately and unlimited end time.
![line-item-set](https://github.com/hotmobmobile/hotmob-js-sdk/blob/master/assets/dfp/line-item-set.jpg)


6. Set Targeting for this Line Item, which Item should share the same inventory of your site with other DFP line items. You also can target to ad units, placements, your network’s inventory or both.
![line-item-set-ad-unit](https://github.com/hotmobmobile/hotmob-js-sdk/blob/master/assets/dfp/line-item-set-ad-unit.jpg)


7. Add a New Custom Creative in the Line Item you created.
![creative-add](https://github.com/hotmobmobile/hotmob-js-sdk/blob/master/assets/dfp/creative-add.jpg)
![creative-add-3rd](https://github.com/hotmobmobile/hotmob-js-sdk/blob/master/assets/dfp/creative-add-3rd.jpg)


8. Paste below code to DFP Code snippet and change the ad code:
Change `adcode` and `divId`, which shall be provided by Hotmob.
```HTML
<script type='text/javascript'>
	var hotmob_tag = window.parent.hotmob_tag || {};
	hotmob_tag.cmd = hotmob_tag.cmd || [];
  
	var adCode = 'adcode';
	var divId = 'div-hotmob-ad-adcode-0';
	
	var thisIframe = window.frameElement;
	var hmDiv = document.createElement('div');
	hmDiv.id = divId;
	hmDiv.style.margin = "0 auto";
	hotmob_tag.cmd.push(function() {
		hotmob_tag.define(adCode, [[%%WIDTH%%, %%HEIGHT%%],[320, 50],[320, 100]] ,'banner',divId);
		hotmob_tag.features.isSmartBanner(true); 
		hotmob_tag.features.setSmartBannerMaxWidth(414);
		if(hotmob_tag.features.setClickMacro){
			hotmob_tag.features.setClickMacro("%%CLICK_URL_UNESC%%",true);
		}
		hotmob_tag.callback.defineOnNoAdCallback(function(e){
		
		});
	});
	hotmob_tag.cmd.push(function() { 
		thisIframe.parentNode.insertBefore(hmDiv, thisIframe);
		hotmob_tag.display(divId); 
	});
</script>
```

9. Complete Name & Other Detail
10. Set this creative not serve into a SafeFrame.
![creative-set](https://github.com/hotmobmobile/hotmob-js-sdk/blob/master/assets/dfp/creative-set.jpg)

11. SAVE Creative.

# FallBack Handle
1. Prepare GFP Tag script as below and insert it between defineOnNoAdCallback() function.

```HTML
<!-- Code snippet -->
<script type='text/javascript'>
	function dfpPassback(hmbanner){
		if(!hmbanner.deviceStopped){
			googletag.cmd.push(function() {
				googletag.defineSlot('/13648685/second_ad_unit', [%%WIDTH%%, %%HEIGHT%%], 'div-gpt-ad-12345678910-0').addService(googletag.pubads());
				googletag.pubads().enableSingleRequest();
				googletag.enableServices();
			});
			googletag.cmd.push(function() { googletag.display('div-gpt-ad-12345678910-0'); });
		}
	}
</script>
<!-- Code snippet -->
```

```JavaScript
/** Code snippet **/
hotmob_tag.callback.defineOnNoAdCallback(function(e){
	dfpPassback(e);
});
/** Code snippet **/
```

2. Prepare GFP Tag script as below and insert it into the bottom of the code snippet.
```HTML
/** Code snippet **/
<script async='async' src='https://www.googletagservices.com/tag/js/gpt.js'></script>
<script>
	var googletag = googletag || {};
	googletag.cmd = googletag.cmd || [];
</script>
<div id='div-gpt-ad-12345678910-0' style='height:250px; width:300px;'></div>
/** Code snippet **/
```

![creative-fallback](https://github.com/hotmobmobile/hotmob-js-sdk/blob/master/assets/dfp/creative-fallback.jpg)


# Demo & Source
You can download [source](https://github.com/hotmobmobile/hotmob-js-sdk/blob/master/example/mobile_dfp_hotmob_integration.html) and visit [demo](https://goo.gl/Y7K71Z) of it for knowing more information about DFP and Hotmob SDK Integration