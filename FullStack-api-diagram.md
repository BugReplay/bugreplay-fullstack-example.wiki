### Full Stack api diagram

This is an eagle eye diagram of how the fullstack (BugReplay) api works together with the BugReplay extension and your backend. The main point here is the bugreplay-recording-uuid being sent to your backend as a Header key. Then the BugReplay api should get this same key back in the "Send" method as a parameter. This will uniquely identify server logs for the current recording only.

![](https://github.com/BugReplay/bugreplay-fullstack-example/blob/main/documentation/fullstack_diagram.png)