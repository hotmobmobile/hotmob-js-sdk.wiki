# Basic Integration

1.) At the top of HTML file, import the below JavaScript in HTML ```<head>``` Tag

```html
<script type="text/javascript">
  var hotmob_tag = hotmob_tag || {};
  hotmob_tag.cmd = hotmob_tag.cmd || [];
  (function() {
    var hm_ads = document.createElement('script');
    hm_ads.async = true;
    hm_ads.type = 'text/javascript';
    var useSSL = 'https:' == document.location.protocol;
    hm_ads.src = (useSSL ? 'https:' : 'http:') +
      '//code.hot-mob.com/api/javascript/sdk4/hotmobtag_min.js';
    var node = document.getElementsByTagName('script')[0];
    node.parentNode.insertBefore(hm_ads, node);
  })();
</script>
```

# Define and Display
2.) For Define and Display Banner Ads, Click [Here](Integrating-Banner)

3.) For Define and Display Popup Ads, Click [Here](Integrating-Popup)

4.) For Define and Display Bottom Banner Ads, Click [Here](Integrating-Bottom-Banner)