**Prerequisites:**

* [Install Alloy on your page](https://github.com/adobe/alloy/wiki/Alpha-program-installation-guide)
* Name your Alloy instance(s) in the "base code"

![](https://github.com/jfkhoury/alloy-wiki-assests/blob/master/3.png)

* [Configure](https://launch.gitbook.io/adobe-experience-platform-web-sdk/get-started/getting-started#configuration) Alloy by calling: `alloy("configure", { ... });`

# Confirm your implementation

We will use the developer tools in your browser to confirm that Alloy is working as expected:

## Step 1: Confirm that Alloy has loaded successfully:

* Go to the Network tab in your developer tools, filter by `alloy.js` (OR whatever you have named the alloy JS file) and make sure the response status is 200 or 302.

* If you have turned debugging on by passing `debug: true` in the configure call, you should start seeing messages in the Console, even before making any API calls:

![](https://github.com/jfkhoury/alloy-wiki-assests/blob/master/2.png)

* If you didn't turn debugging on, you can type `alloy` in the console, and it should output a function:

![](https://github.com/jfkhoury/alloy-wiki-assests/blob/master/5.png)

## Step 2: Confirm that the `viewStart` request was successful:

* [Make a `viewStart` call](https://launch.gitbook.io/adobe-experience-platform-web-sdk/get-started/getting-started#starting-a-view) and confirm that it's working as expected:

* Open the Network tab, filter by "interact". You should see 2 requests: First one with status 204 (CORS preflight) and the second with status 200. Select the 200. 

* If you scroll all the way to the bottom in the right pane, You should see the following:
If this was your first visit to this page, the request payload will NOT contain an ECID:

![](https://github.com/jfkhoury/alloy-wiki-assests/blob/master/7.png)


* Select the `Preview` tab to view the response. You should see the following:

![](https://github.com/jfkhoury/alloy-wiki-assests/blob/master/8.png)

**Explanation:**

A `handle` array with fragments/objects containing information from the server:

* `type: "activation:push"`: URL and Cookie destinations.
* `type: "personalization"`: Offers from Target
* `type: "identity:persist"`: Identities that should be stored on the client. In this case, it's the ECID.


## Step 3: Confirm that Alloy has stored the ECID and cookie destinations in cookies:

* Confirm that the ECID and cookie destinations have been set in cookies:
While still in the Preview tab, expand the first fragment: `type: "activation:push"` and notice the 2 cookie destinations.

![](https://github.com/jfkhoury/alloy-wiki-assests/blob/master/9.png)

* Now switch to the `Application` tab, select `Cookies` then your domain name; you should see (at least) those 3 cookies:

![](https://github.com/jfkhoury/alloy-wiki-assests/blob/master/11.png)


## Step 4: Confirm that Alloy has triggered the URL destinations

* Open the Network tab and filter by: `type=urldestination`

You should see 2 requests:

1. http://edgegateway.azurewebsites.net/dests?type=urldestination&d_uuid=79653899615727305204290942296930013269

This request should have a `referrer` in the header because it was configured to **NOT** hide the referrer: 

![](https://github.com/jfkhoury/alloy-wiki-assests/blob/master/13.png)


2. http://edgegateway.azurewebsites.net/dests?type=urldestination

This request should **NOT** have a `referrer` in the header because it was configured to hide the referrer: (Notice the `hideReferer: 0`)

![](https://github.com/jfkhoury/alloy-wiki-assests/blob/master/12.png)








