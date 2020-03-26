The router module lets you create controller classes with methods as route handlers.

## Installation

`npm install @leapjs/router`

## Using Request and Response

You can use the request and response objects by injecting them into the method using `@Req` and `@Res`

```typescript
import { Request, Response } from 'express';
import { Controller, Req, Res, Get } from 'routing-controllers';

@Controller()
export class UserController {
  @Get('/users')
  getMany(@Req() request: Request, @Res() response: Response) {
    return response.send('No users found!');
  }
}
```

#### Prefix all controllers routes

If you want to prefix all your routes, e.g. `/v1` you can use `prefix` option in `LeapApplication`:

```typescript
application.create(new ExpressAdapter(), {
  prefix: 'v1',
  ...
});
```

#### Controllers with base routes

You can prefix all specific controller routes with base route

```typescript
@Controller('/users')
export class UserController {
  // ...
}
```

#### Inject route parameters

You can use `@Param` decorator to inject parameters into your route handler

```typescript
@Get("/users/:id")
getOne(@Param("id") id: string) {
}
```

#### Inject query parameters

To inject query parameters, use the `@QueryParam` decorator

```typescript
@Get("/users")
getUsers(@QueryParam("limit") limit: number) {
}
```

#### Inject request body

To inject request body, use `@Body` decorator:

```typescript
@Post("/users")
saveUser(@Body() user: User) {
}
```

If you provide a class type to the parameter that is decorated with `@Body()`, [class-transformer](https://github.com/typestack/class-transformer) is used internally to automatically create an instance of the given class type from the data received in request body.

#### Inject request header parameters

To inject a specific header, use `@Header` decorator:

```typescript
@Post("/users")
saveUser(@Header("authorization") token: string) {
}
```

If you want to inject all the headers use `@Headers()` decorator.

#### Inject cookie parameters

To get a specific cookie, use `@Cookie` decorator:

```typescript
@Get("/users")
getUsers(@Cookie("token") token: string) {
}
```

If you want to inject all cookies use `@Cookies()` decorator.

#### Inject uploaded file

To inject an uploaded file, use `@File` decorator:

```typescript
@Post("/files")
saveFile(@File("fileName") file: File) {
}
```

You can also specify uploading options to multer this way:

```typescript
const fileUploadOptions = {
  storage: multer.diskStorage({
    destination: (req, file, callback): void => {
      const type = file.fieldname;
      const path = `./storage/${type}`;
      if (!existsSync(path)) {
        mkdirSync(path);
      }
      callback(null, path);
    },
    filename: (req, file, callback): void => {
      callback(null, `${Date.now()}.txt`);
    },
  }),
  fileFilter: (req: any, file: any, callback: any): void => {
    callback(null, file);
  },
  limits: {
    fieldNameSize: 255,
    fileSize: 1024 * 1024 * 2,
  },
};

@Post("/files")
saveFile(@File("fileName", fileUploadOptions) file: File[]) {
}
```

To inject multiple uploaded files use the `@Files` decorator instead.

```typescript
@Files({
  options: fileUploadOptions,
  fields: [
    { name: 'cleaning', maxCount: 3 },
    { name: 'detailing', maxCount: 4 },
  ],
})
```

You can also install multer's file definitions via typings, and use `files: File[]` type instead of `any[]`.

## Using middlewares

You can use any existing express middleware, or create your own.
To create your middlewares there is a `@Middleware` decorator,
and to use already exist middlewares there are `@UseBefore` and `@UseAfter` decorators.

### Use existing middleware

There are multiple ways to use middleware. For eg.,

To apply middleware to specific routes

```typescript
import {Controller, Get, UseBefore} from "routing-controllers";
import Authentication from 'common/middleware/auth';

// ...

@Get("/users/:id")
@UseBefore(accessControl())
@UseBefore(Authentication)
getOne(@Param("id") id: number) {
    // ...
}
```

This way the Authentication and accessControl() middleware will be applied only for `getOne` route handler and will be executed before the route handler runs. 

The order In the above example, first the Authentication middleware runs and then passes onto accessControl()

To execute middleware after action use `@UseAfter` decorator instead.