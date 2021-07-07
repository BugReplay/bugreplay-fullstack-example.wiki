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

The demo app looks like this:

![](https://github.com/BugReplay/bugreplay-fullstack-example/blob/main/documentation/demo-app.png)

You can simply paste in your API Key and it will stick around until you need it. 

## Environment variables

Wether you run things locally (you can use a .env file in the root of the project) or an online deployment service you're going to need an environment variable to store your SECRET e.g. 

```
SECRET=yoursupersecretsecret
```

Optionally you could also change the PORT the node/express server runs on. You can point your callback here directly if you don't need to set up the demo app.

```
PORT=8002
```
