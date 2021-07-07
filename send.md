## The "Send" method

The "Send" method is the core way of communicating with the BugReplay full stack API. Basically this will allow you to send any payload from the server side code of the app you are recording with the BugReplay web extension. This will give you not only and idea of what happens on the frontend, but will also allow you to send specific data from the backend and it will be displayed back in sync with the video on your BugReplay report video. 

The send method can be of two main types: a **log** or a **stacktrace**. In either case the payload you decide to send will be a string. It can be any content, raw, xml, json. If it's JSON we'll make sure to display a nice tree in the report video player though, so that might be good to know. The two fields in the request body's JSON for this kind of payload are:

- payload
- metadata

An example of a call with javascript might be as follows: 

```javascript 
var myHeaders = new Headers();
myHeaders.append("Authorization", "Bearer **YourBugReplayAPIKEy**");
myHeaders.append("Content-Type", "application/json");

var raw = JSON.stringify({
  "uuid": "asdf-ghjk-klzx-1234",
  "type": "log",
  "payload": "{\"a\":1,\"b\":\"a sample log text\"}",
  "level": "info",
  "timestamp": 1622706694345,
  "metadata": "{\"anything_useful\":\"\"can be added here\"}",
  "title": "sample log today",
  "origin": "Wonderful Linux Server #2"
});

var requestOptions = {
  method: 'POST',
  headers: myHeaders,
  body: raw,
  redirect: 'follow'
};

fetch("https://dev-app.bugreplay.com//api/fullstack/v1/send", requestOptions)
  .then(response => response.text())
  .then(result => console.log(result))
  .catch(error => console.log('error', error));
```

## The JSON request body

Let's have a better look at what can be sent in the JSON request body:

```javascript 
var raw = JSON.stringify({
  "uuid": "asdf-ghjk-klzx-1234",
  "type": "log",
  "payload": "{\"a\":1,\"b\":\"a sample log text\"}",
  "level": "info",
  "timestamp": 1622706694345,
  "metadata": "{\"anything_useful\":\"\"can be added here\"}",
  "title": "sample log today",
  "origin": "Wonderful Linux Server #2"
});
```

## The JSON response body

1. If there is no recording running on the web extension or the callback method with the uuid somehow failed the "send" call will return this:

```json
{
  "success": "false",
  "error": [
    {
      "code": 1063,
      "error_name": "ErrFullStackAPINoRecording",
      "message": "No active recording found. Discarding request."
    }
  ]
}
```

2. If the api key is invalid or you are logged in with a different account while recording the "send" call will return this:

```json
{
  "success": "false",
  "error": [
    {
      "code": 1010,
      "error_name": "ErrUserNotLoggedIn",
      "message": "User is not logged in!"
    }
  ]
}
```