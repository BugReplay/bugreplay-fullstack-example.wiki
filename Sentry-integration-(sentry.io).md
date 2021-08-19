## Setting up your BugReplay account Integration with Sentry

Along with BugReplay Fullstack come some third party integrations to make your life easier if you're already using those tools actively in your workflow. 

To integrate your Sentry account please make sure you have the Fullstack Addon on the BugReplay account you're using. Then go to the Integrations link on the left.

![](https://github.com/BugReplay/bugreplay-fullstack-example/blob/main/documentation/integrations_menu.png)

Once on the Integrations page locate "Sentry" and click on the "Add" button. A form will be shown like this: 

![](https://github.com/BugReplay/bugreplay-fullstack-example/blob/main/documentation/sentry_form.png)

What you need to insert there are your sentry Organization Slug (which you can find in your Organization Settings on Sentry) and the Project you want to use (in Sentry click on Projects, select your project and you'll find the Project ID in your URL like this: https://sentry.io/organizations/bugreplay-md/projects/bugreplay-md/?project=5879121 , N.B. Your organization slug is also in the URL)

Then click on "Save" to add the Sentry data to your BugReplay account. 

## Using BugReplay with Sentry in your code

```javascript
const Sentry = require("@sentry/node");
const SENTRY_DSN = process.env.SENTRY_DSN || ''; // Your Sentry DSN string
```

Then when you call Sentry also make sure to grab the Bugreplay recording from the Header and send it along to Sentry as a tag:

```javascript
 var brHeader = req.header('bugreplay-recording-uuid')
    if (!brHeader) {
        return res.json({
            "success": "false",
            "error": "No BugReplay-Recording-UUID, doing nothing"
        })
    }

    Sentry.init({
        dsn: SENTRY_DSN,

        // Set tracesSampleRate to 1.0 to capture 100%
        // of transactions for performance monitoring.
        // We recommend adjusting this value in production
        tracesSampleRate: 1.0,
    });

    const transaction = Sentry.startTransaction({
        op: "test",
        name: "My First Test Transaction",
    });

    try {
        bugreplay_foo();
    } catch (e) {
        Sentry.setTag("bugreplay-recording-uuid", brHeader);
        Sentry.captureException(e);
    } finally {
        console.log("Finishing transaction")
        transaction.finish();
    }
```

The really important line in order to sync the BugReplay recording and your Sentry data is the one that goes: 

```javascript
    Sentry.setTag("bugreplay-recording-uuid", brHeader);
```

### Using Sentry with Express

In order to handle errors in your express app you first of all need to set the error handlers. By default, errorHandler will capture only errors with a status code of 500 or higher. If you want to change it, provide it with the shouldHandleError callback, which accepts middleware errors as its argument and decides, whether an error should be sent or not, by returning an appropriate boolean value.

```javascript
app.use(
  Sentry.Handlers.errorHandler({
    shouldHandleError(error) {
      // Capture all 404 and 500 errors
      if (error.status === 404 || error.status === 500) {
        return true;
      }
      return false;
    },
  })
);
```

### Sentry Middleware Code (Typescript)

```typescript
import * as http from 'http';
import * as Sentry from '@sentry/node';
 
interface MiddlewareError extends Error {
 status?: number | string;
 statusCode?: number | string;
 status_code?: number | string;
 output?: {
   statusCode?: number | string;
 };
}
 
/**
* The code below MUST be declared as a function, not closure,
* otherwise Express will fail to execute this handler
*
* Important: should have 4 params, even if they are not used
*
* This will extract the BugReplay fullstack header and then call the default sentry middleware
*/
function sentryErrorMiddleware(
 e: MiddlewareError,
 req: http.IncomingMessage,
 res: http.ServerResponse,
 next: (error: MiddlewareError) => void
) {
 const brHeader = req.headers['bugreplay-recording-uuid'] as string;
 const sentryErrorHandler = Sentry.Handlers.errorHandler({
   shouldHandleError(error: MiddlewareError) {
     if (error.status >= 500) {
       if (brHeader) {
         Sentry.setTag('bugreplay-recording-uuid', brHeader);
       }
       return true;
     }
 
     return false;
   }
 });
 sentryErrorHandler(e, req, res, (error: MiddlewareError) => {
   // Reset the tag to not reuse it elsewhere
   Sentry.setTag('bugreplay-recording-uuid', '');
   next(error);
 });
}
 
export default sentryErrorMiddleware;
```

## Displaying the Sentry data from your BugReplay report video

Once you have made a BugReplay recording of your backend with the correct Sentry calls, including the one where you send along the BugReplay recording header, you will see a tab called "Integrations" and there will be a link to your Sentry account with a custom search query that includes the tag you created with the bugreplay-recording-uuid for the specific report recording you are looking at. So you'll conveniently only see the sentry data pertaining to your recording. 

![](https://github.com/BugReplay/bugreplay-fullstack-example/blob/main/documentation/sentry_videoplayer.png)

Which will open a tab directly to your filtered data on Sentry like this:

![](https://github.com/BugReplay/bugreplay-fullstack-example/blob/main/documentation/sentry_tab.png)