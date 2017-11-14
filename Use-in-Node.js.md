# How can I use this SDK in Node.js environment?

Node.js by default does not implement `XMLHttpRequest` which is used by browsers (and other browser specific classes), therefore to support Node.js we needed to implement separate adapter using the built-in [HTTP](https://nodejs.org/api/http.html) class. In order to use this, initialize your `DeliveryClient` with `isNodeJsEnvironment` parameter set to `true`:

```typescript
var deliveryClient = new DeliveryClient(config, true);
```

For information how to use the SDK, visit [JavaScript documentation](https://github.com/Enngage/KenticoCloudDeliveryTypeScriptSDK/wiki/JavaScript-SDK).