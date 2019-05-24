**Quick note**: This installation guide is required only for the Alpha program. Eventually (hopefully in Beta), here's how you will be able to build and retrieve Alloy:

* For Launch customers: use the Alloy Launch extension.
* For non Launch customer: There will be a new UI in Launch to build the library, then reference it from the CDN or download it and host it on your servers. (This idea is not finalized yet)


# Installation:

### Step 1:
Copy and paste the following "base code" as high as possible in the <head> tag of your HTML.  This code will define the variable "alloy" on the window, so it needs to run before any API calls are made.


```javascript
<script>
  !function(n,o){o.forEach(function(o){n[o]||((n.__alloyNS=n.__alloyNS||
  []).push(o),n[o]=function(){var u=arguments;return new Promise(
  function(i,l){n[o].q.push([i,l,u])})},n[o].q=[])})}
  (window,["alloy"]);
</script>
```


### Step 2:

Retrieve the `alloy.js` library and load it right after the "base code".


2 ways to retrieve and load `alloy.js`:


* Download `alloy.js` from the Github releases page, host it yourself and load it on your page in a script tag: https://github.com/adobe/alloy/releases 
NOTE: Choose the latest release, click on `Assets` then on `alloy.js` to download the library.

* Reference `alloy.js` directly from Github which will act as a CDN - Example: https://github.com/adobe/alloy/releases/download/alpha/alloy.js
NOTE: To get the `alloy.js` full URL, choose the latest release on the `Github.com releases page`, hover over `alloy.js` in the assets section, right click and select: "Copy Link Address".


Let's say you chose to reference `alloy.js` directly from Github and NOT host it on your server, here's your script tag that should be placed right after the "base code": (Loading async in this example)

```
<script src="https://github.com/adobe/alloy/releases/download/alpha/alloy.js" async></script>
```

The alloy javascript file can be loaded asynchronously because any calls on the API will be queued by the base code, and then processed once the javascript is loaded.

### Step 3:

[Configure Alloy](https://launch.gitbook.io/adobe-experience-platform-web-sdk/get-started/getting-started#configuration)