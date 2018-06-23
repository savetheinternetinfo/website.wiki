Using the cache is straightforward:

```ts
import CacheService from './services/CacheService';

// Create the instance in the global space!
let cache = new CacheService(600);


app.get('/CacheService', (req, res) => {
    cache.get("key", () => {
        // This function will be triggered if the cache key was not found
        console.log("Inserting into CacheService");

        return Promise.resolve("value!");
    }).then(value => {
        // This will be triggered once the promise in the Cache callback resolves
        // Or if the key was found in the cache
        console.log("Got it");
        console.log(value);

        res.send(value)
    });
});
```

Requesting the `/CacheService` route the first time will generate the following output on the server console:

```
Inserting into CacheService
Got it
value!
```

Requesting the route for a second time prints:

```
Got it
value!
```

So the value was fetched from the cache.
