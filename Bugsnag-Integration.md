### Setting up your BugReplay account Integration with Bugsnag

Along with BugReplay Fullstack come some third party integrations to make your life easier if you're already using those tools actively in your workflow.

To integrate your Bugsnat account please make sure you have the Fullstack Addon on the BugReplay account you're using. Then go to the Integrations link on the left.

![](https://github.com/BugReplay/bugreplay-fullstack-example/blob/main/documentation/integrations_menu.png)

Once on the Integrations page locate "Bugsnag" and click on the "Add" button. A form will b e shown like this:

![](https://github.com/BugReplay/bugreplay-fullstack-example/blob/main/documentation/bugsnag_integration_form.png)

Please insert your company and project in the form.

Then click on "Save" to add the Bugsnag integration to your BugReplay account. Of course you need to be signed in to your Bugsnag account in your browser for this to fully work.

### Using BugReplay with Bugsnag in your code

if you have fullstack enabled and are recording a bugreplay report on your own site you can do this from the backend:

Now make sure to initialize Bugsnag like this:

First you need to get the **bugreplay-recording-uuid** from the request header like this (app is the express instance):
N.B. The BUGSNAG_API_KEY constant is an environment variable you need to set, or you could just give it your bugsnag_api_key value directly. 

```javascript
const BUGSNAG_API_KEY = process.env.BUGSNAG_API_KEY || '';

var Bugsnag = require('@bugsnag/js')
var BugsnagPluginExpress = require('@bugsnag/plugin-express')
Bugsnag.start({
    apiKey: BUGSNAG_API_KEY,
    plugins: [BugsnagPluginExpress]
})
var middleware = Bugsnag.getPlugin('express')

app.use(middleware.requestHandler)
app.use(middleware.errorHandler)
```

```javascript
var brHeader = req.header('bugreplay-recording-uuid')
    if (!brHeader) {
        return res.json({
            "success": "false",
            "error": "No BugReplay-Recording-UUID, doing nothing"
        })
    }

```

And then you can simply log and make sure that the brHeader value is in the log you are sending e.g. 

```javascript
Bugsnag.notify(new Error("[" + brHeader + "] This is a sample error that should go to Bugsnag from the fullstack example app"))
```

### Displaying the Bugsnag data from your BugReplay report video

Once you have made a BugReplay recording of your backend with the correct Bugsnag entries, where you made sure to send along the BugReplay recording header, you will see a tab called "Bugsnag" and there will be a link to your Bugsnag account with a custom search query that includes the tag you created with the bugreplay-recording-uuid for the specific report recording you are looking at. So you'll conveniently only see the bugsnag dashboard entries pertaining to your recording.

![](https://github.com/BugReplay/bugreplay-fullstack-example/blob/main/documentation/bugsnag_videoplayer.png)

Which will open a tab directly to your filtered data on Bugsnag