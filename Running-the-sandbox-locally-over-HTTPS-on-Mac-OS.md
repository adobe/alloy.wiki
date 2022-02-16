In certain testing scenarios it can be important to test using a SSL cert. `mkcert` makes this easy to do locally. Use the following steps to setup your local environment to test cross-domain iframe requests. If you only need one domain, skip the alternate-alloyio.com steps. Remember to remove your /etc/hosts entry for alloyio.com if you want to go back to the live sandbox.

Install mkcert and create a certificate
```
brew install mkcert
cd sandbox
mkcert "alloyio.com" "alternate-alloyio.com"
```

Edit your /etc/hosts file to include these lines:
```
127.0.0.1 alloyio.com
127.0.0.1 alternate-alloyio.com
```

Run these commands in the sandbox folder in different terminal windows:
```
HTTPS=true SSL_CRT_FILE=./alloyio.com+1.pem SSL_KEY_FILE=./alloyio.com+1-key.pem HOST=alloyio.com npm start
HTTPS=true SSL_CRT_FILE=./alloyio.com+1.pem SSL_KEY_FILE=./alloyio.com+1-key.pem HOST=alternate-alloyio.com npm start
```

Visit https://alternate-alloyio.com:3001/iframed.html
Make sure that the cookies can be written to the alternate-alloyio.com domain from inside the iframe.
