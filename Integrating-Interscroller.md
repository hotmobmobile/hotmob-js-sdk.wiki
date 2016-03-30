# Interscroller Integration
This document describes the detail process of integrating the Hotmob Interscroller Ads into your Website.

# Prerequisites
* Integrated Hotmob JavaScript SDK into your website. Click [Here](Base-Integrating-Hotmob-JavaScript-SDK) if you have not to do the base integration.
* Please contact Hotmob to obtain corresponding `Ad Code` and `Div Id` for your integration.

# Tag Definition and Display
After Integrated JavaScript SDK [base integration](Base-Integrating-Hotmob-JavaScript-SDK),  import the below JavaScript in HTML `<head>` Tag at the top of HTML file.

```html
<head>
	<script type='text/javascript'>
	hotmob_tag.cmd.push(function() {
		hotmob_tag.define('ad_code_provided_by_hot_mob', [[320, 50],[320,100]] ,'banner','div-hotmob-ad-provide_by_hot_mob-0');	
		hotmob_tag.features.setStopCallingOnOSs(['android','windows']);
	});
	</script>
</head>
<body>
	<!-- you website content ... -->
	<div id='div-hotmob-ad-provide_by_hot_mob-0' style='height:1px; width:320px;'>
		<script type='text/javascript'>
			hotmob_tag.cmd.push(function() { 
				hotmob_tag.display('div-hotmob-ad-provide_by_hot_mob-0'); 
			});
		</script>
	</div>
	<!-- you website content ... -->
</body>
```

## Callback Features and Additional Features
The Definition of Callback and Additional features are same with Normal [Banner](Integrating-Banner),
Please click [Callback Features](Integrating-Banner#definition-of-callback-features) and [Additional Features](Integrating-Banner#definition-of-additional-features) for the Detail of Features Definition

#Best Practice
Every app developers should ensure that the Hotmob Intersroller Banner Should not be serve by another Ad serving
