The demo app can be run either locally with 

```
npm run start
``` 

to run the node/express server 

and

```
npm run start-demo
```

to run the frontend site (by default on localhost:3003)

In order to get a deployable package simply run:

``` 
npm run build
``` 

and then deploy e.g. (heroku) 

```
git push heroku main
```
the package will run as expected since express will be serving the react demo app as a static page.

The demo app looks like this:

![](https://github.com/BugReplay/bugreplay-fullstack-example/blob/main/documentation/demo-app.png)

You can simply paste in your API Key and it will stick around until you need it. 

## How to use this example app

Just run an extension recording on the url you deployed this sample app to and hit the "Send" button a couple of times during an extension recording. The extension will generate a unique recording uuid and send it along in the request headers to your example site, the test_send method will extract the uuid from the header and send it along to the actual "Send" call to the BugReplay FullStack API Layer. You can then see the results in your report video in the "Server Logs" tab.



