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
    googletag.defineSlot('/xxxxxx/xxxxxxxx', [300, 250], 'div-gpt-ad-1493018922345-0').addService(googletag.pubads());
    googletag.pubads().enableSingleRequest();
    googletag.enableServices();
  });
</script>
</head>
```

* Prepare Definition and Display code of Hotmob Banner. Which mostly generate by Hotmob Backend System. Click [Here](Integrating-Banner#tag-definition-and-display) if you have not to do the Banner integration.

* Please contact Hotmob to obtain corresponding `Ad Code` and `Div Id` for your integration.

# Supported Waterflow
![Waterflow](https://github.com/hotmobmobile/hotmob-js-sdk/blob/master/assets/Google%20DFP%20Hotmob%20SDK%20Integration.jpg)

# Request Hotmob Ads by DFP
### Create Line Item and Creative
1. Create Line Item in your order, which Item should share the same Ad unit of your site with other DFP line items.
2. Set Inventory sizes, which should follow line item of your site or provided the size by Hotmob.
3. Set Type and Goal % of remaining impressions, Shall only set to Network or Sponsorship, depends on another line item on your site. 
4. Set Start time and End time, We suggest start immediately and unlimited end time.
5. Add a New Custom Creative in the Line Item you created.
6. Paste below code to DFP Code snippet and change the ad code:
```html
<script type='text/javascript'>
	window.parent.hotmob_tag.cmd.push(function() { 
		window.parent.hotmob_tag.display('div-hotmob-ad-provide_by_hot_mob-0'); 
	});
</script>
```
7. Set this creative not serve into a SafeFrame and Save it.

# Demo & Source
You can download [source](https://github.com/hotmobmobile/hotmob-js-sdk/blob/master/example/mobile_dfp_hotmob_integration.html) and visit [demo](https://goo.gl/Y7K71Z) of it for knowing more information about DFP and Hotmob SDK Integration