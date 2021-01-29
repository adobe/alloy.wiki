TestCafe operates in a way that irrespective of the fact that you are testing a locally hosted website or a publicly available one, all traffic goes through your local machine which runs the TestCafe instance. A local BrowserStack setup is required in order to run the functional tests.  

A BrowserStack account is required and you should have downloaded the appropriate BrowserStackLocal binary. Link to download https://www.browserstack.com/local-testing/automate, follow the instructions to start a BrowerStackLocal tunnel.

Once a tunnel connection is established, both unit tests and functional tests are available for running. The scripts are as follows:

* `test:unit:browserstack:ci` To run unit tests cross browser
* `test:functional:ci:ipp` Run functional tests 

For Adobe Employees that would like access to a BrowerStack account, please follow the instructions found in our internal wiki. 