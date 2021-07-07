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

In order for the callback to be reached by our servers you'll need to either ngrok localhost:3003 to something useable or you could deploy the whole forked and setup project to a service like heroku. 
In order to get a deployable package simply run:

``` 
npm run build
``` 

and then deploy e.g. (heroku) 

```
git push heroku main
```
the package will run as expected since express will be serving the react demo app as a static page.