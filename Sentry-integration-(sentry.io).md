Along with BugReplay Fullstack come some third party integrations to make your life easier if you're already using those tools actively in your workflow. 

To integrate your Sentry account please make sure you have the Fullstack Addon on the BugReplay account you're using. Then go to the Integrations link on the left.

![](https://github.com/BugReplay/bugreplay-fullstack-example/blob/main/documentation/integrations_menu.png)

Once on the Integrations page locate "Sentry" and click on the "Add" button. A form will be shown like this: 

![](https://github.com/BugReplay/bugreplay-fullstack-example/blob/main/documentation/sentry_form.png)

What you need to insert there are your sentry Organization Slug (which you can find in your Organization Settings on Sentry) and the Project you want to use (in Sentry click on Projects, select your project and you'll find the Project ID in your URL like this: https://sentry.io/organizations/bugreplay-md/projects/bugreplay-md/?project=5879121 , N.B. Your organization slug is also in the URL)

Then click on "Save" to add the Sentry data to your BugReplay account. 