## The Callback method

The callback method is the entry point for BugReplay to reach your server code and send you the unique identifier of the recording that is being started with the web extension. This will allow you to send along data the the BugReplay FullStack api and we will know what recording it belongs to so that it can be shown in the BugReplay report video player. 


```javascript
const SECRET = process.env.SECRET || "secret"
var currentUUID = "";

app.post('/callback', (req, res) => {
    let uuid = req.body.uuid
    let secret = req.body.secret
    if (secret != SECRET) {
        res.status(401)
        console.error("401 in send_uuid. Secret is wrong.")
        return res.json({
            "success": "false",
            "error": "incorrect secret"
        })
    }
    currentUUID = uuid;
    res.json({
        "success": "true",
        "uuid": currentUUID
    })
});
```

N.B. in this example your **currentUUID** var will be then used to send data during the BugReplay extension recording. 

[Next: How to send data to the FullStack api](https://github.com/BugReplay/bugreplay-fullstack-example/wiki/send)