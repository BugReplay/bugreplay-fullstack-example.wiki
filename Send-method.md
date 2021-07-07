## The "Send" method

The "Send" method is the core way of communicating with the BugReplay full stack API. Basically this will allow you to send any payload from the server side code of the app you are recording with the BugReplay web extension. This will give you not only and idea of what happens on the frontend, but will also allow you to send specific data from the backend and it will be displayed back in sync with the video on your BugReplay report video. 

The send method can be of two main types: a **log** or a **stacktrace**. In either case the payload you decide to send will be a string. It can be any content, raw, xml, json. If it's JSON we'll make sure to display a nice tree in the report video player though, so that might be good to know. The two fields in the request body's JSON for this kind of payload are:

- payload
- metadata

An example of a call with javascript might be as follows: 

```javascript 
var myHeaders = new Headers();
myHeaders.append("Authorization", "Bearer JVyzOycvuMduYV2I2S6qZx5fkW9wck0boYhOl+VnNiE=");
myHeaders.append("Content-Type", "application/json");
myHeaders.append("Cookie", "integration_session=MTYyNTEzMzc4N3xOd3dBTkU4M1JrZE1NMDh6U3pKSU1rOVBVVkphVUUwelUxSlJORVpSUkUxSFRFUkVSRUZIVWpkWVNqZElRMFpJU2xCVVZsQkhNMUU9fCZ2ulPJOpCYHXzPKTSucP0DfX7pQ2Ihnf_EcVwlxKOm");

var raw = JSON.stringify({
  "uuid": "123456",
  "type": "log",
  "payload": "{\"a\":1,\"b\":\"a sample text\"}",
  "level": "info",
  "timestamp": 1622706694345,
  "metadata": "{\"metadataliveshere\":\"\"blabla\"}",
  "title": "sample exception today",
  "origin": "Fabio's Macbook Pro 16"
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
  "uuid": "123456",
  "type": "log",
  "payload": "{\"a\":1,\"b\":\"a sample text\"}",
  "level": "info",
  "timestamp": 1622706694345,
  "metadata": "{\"metadataliveshere\":\"\"blabla\"}",
  "title": "sample exception today",
  "origin": "Fabio's Macbook Pro 16"
});
```