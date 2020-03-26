# Security

In this section we cover steps that leap takes to help you to increase the security of your applications.

[Helmet](https://github.com/helmetjs/helmet) is included along with leap and is automatically configured as a middleware when you call create a new `LeapApplication`

Leap makes use of the Express [cors](https://github.com/expressjs/cors) package. CORS is enabled by default. You can also pass in a list of whitelisted domains when you create a new `LeapApplication` by passing in an array of allowed domains

```typescript
application.create(new ExpressAdapter(), {
    whitelist: configuration.whitelistedDomains,
    ...
  });
```
