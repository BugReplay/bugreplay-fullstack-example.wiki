# Send method Examples in different programming languages

## Javascript

```javascript
var myHeaders = new Headers();
myHeaders.append("Authorization", "Bearer apikey");
myHeaders.append("Content-Type", "application/json");

var raw = JSON.stringify({
  "uuid": "asdf-ghjk-zxcv-1234",
  "type": "log",
  "payload": "{\"a\":1,\"b\":\"a sample text\"}",
  "level": "info",
  "timestamp": 1622706694345,
  "metadata": "{\"metadataliveshere\":\"\"usefulmetadatahere\"}",
  "title": "sample log today",
  "origin": "backend server #1"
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
