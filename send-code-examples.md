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

## Ruby
```ruby
require "uri"
require "json"
require "net/http"

url = URI("https://dev-app.bugreplay.com//api/fullstack/v1/send")

https = Net::HTTP.new(url.host, url.port)
https.use_ssl = true

request = Net::HTTP::Post.new(url)
request["Authorization"] = "Bearer apikey"
request["Content-Type"] = "application/json"

request.body = JSON.dump({
  "uuid": "asdf-ghjk-zxcv-1234",
  "type": "log",
  "payload": "{\"a\":1,\"b\":\"a sample text\"}",
  "level": "info",
  "timestamp": 1622706694345,
  "metadata": "{\"metadataliveshere\":\"\"usefulmetadatahere\"}",
  "title": "sample log today",
  "origin": "backend server #1"
})

response = https.request(request)
puts response.read_body

```

## GO
```golang
package main

import (
  "fmt"
  "strings"
  "net/http"
  "io/ioutil"
)

func main() {

  url := "https://dev-app.bugreplay.com//api/fullstack/v1/send"
  method := "POST"

  payload := strings.NewReader(`{
    "uuid" : "asdf-ghjk-zxcv-1234",
    "type" : "log",
    "payload" : "{\"a\":1,\"b\":\"a sample text\"}",
    "level": "info",
    "timestamp" : 1622706694345,
    "metadata":"{\"metadataliveshere\":\"\"usefulmetadatahere\"}",
    "title" : "sample log today",
    "origin":"backend server #1"
}`)

  client := &http.Client {
  }
  req, err := http.NewRequest(method, url, payload)

  if err != nil {
    fmt.Println(err)
    return
  }
  req.Header.Add("Authorization", "Bearer apikey")
  req.Header.Add("Content-Type", "application/json")

  res, err := client.Do(req)
  if err != nil {
    fmt.Println(err)
    return
  }
  defer res.Body.Close()

  body, err := ioutil.ReadAll(res.Body)
  if err != nil {
    fmt.Println(err)
    return
  }
  fmt.Println(string(body))
}
```