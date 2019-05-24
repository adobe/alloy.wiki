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





