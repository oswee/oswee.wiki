Scratchpad.

Wss Gateway should just do the request forwarding. No any other logic should go there. This means, that every public endpoint should know how to register itself in the Gateway. Or... service names can be used as a parameter.

```ts
{
  service: "core.api.oswee.com", // <---
  ....
  rpc: "SubscribeModulesChannel",
  message: {
    name: "SubscribeModulesChannelRequest",
    body: {
      parent: action.payload.id,
      page_size: action.payload.pageSize,
      page_token: action.payload.pageToken,
    },
  },
}
```
So, by the service name Wss Gateway can try to call that service directly. If it fails, returns just an error. This way i don't need probably to maintain whole service registry thing.

Other thing to keep on mind is the "event store". As i imagine... every single wss message should be captured in the "even store" (Kafka). Later the downstream will handle that message.

[![IMAGE ALT TEXT](http://img.youtube.com/vi/vd3ZXnX6wW8/0.jpg)](http://www.youtube.com/watch?v=vd3ZXnX6wW8 "Video Title")
