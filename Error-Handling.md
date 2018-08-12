Throw a new error is pretty easy

```ts
import sendError from "../util/error";
```
[...]
```ts
app.get("/", (req, res) => {
    do.myWork().then(() => {
        // Handle something
    }).catch((err) => {
        sendError(req, res, err); // Send the Error
    });
});
```

This will show a 500 page and if the hostname is `localhost:3000` or `dev.savetheinternet.info` it will show the error message