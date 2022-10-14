# Objective
This document describe how to terminate banner in your page 

# For Plain Javascript
```Javascript
<script>
  function terminateBanner = () => {
    window.document.querySelector('div.hotmob-ad-container').remove()
    window.document.querySelector('iframe.hotmob-ad-iframe').remove()
  }
  //You can trigger the function with different situation
</script>
```

# For React/Next.js
We suggest wrap the banner as component, and handle it in Lifecycle method,
```Javascript
componentWillUnmount () {
  window.document.querySelector('div.hotmob-ad-container').remove()
  window.document.querySelector('iframe.hotmob-ad-iframe').remove()
}
```

If you integrate the ad within the page directly, you can close the ad with different ways. The following example will close the ad when page change
```Javascript
//If you are using react framework, e.g. Next.js
useEffect(() => {
  const handleRouteChange = () => {
    window.document.querySelector('div.hotmob-ad-container').remove()
	window.document.querySelector('iframe.hotmob-ad-iframe').remove()
  }
  router.events.on('routeChangeStart', handleRouteChange)
  return () => {
    router.events.off('routeChangeStart', handleRouteChange)
  }
}, [])

//If you are not using any React framework
import * as React from 'react';
import { useLocation } from 'react-router-dom';

function App() {
  let location = useLocation();

  React.useEffect(() => {
    window.document.querySelector('div.hotmob-ad-container').remove()
	window.document.querySelector('iframe.hotmob-ad-iframe').remove()
  }, [location]);

  return (
    // ...
  );
}