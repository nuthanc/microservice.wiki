### Error Handler middleware

* Only requirement for being error-handling middleware is having 4 arguments with the correct order
* Very important goal: Consistent error message
* Wire error-handler to index.ts or app.ts of various services
```ts
app.use(errorHandler);
```
* Then in signup.ts(auth service), throw an Error instead of sending the error as response(For consistent structured error response)
```ts
if (existingUser) {
      throw new BadRequestError('Email in use');
}
```
* When Error is thrown, it's **automatically picked up by that error-handler middleware**
```ts
// error-handler.ts
import { Request, Response, NextFunction } from 'express';
import { CustomError } from '../errors/custom-error';

export const errorHandler = (
  err: Error,
  req: Request,
  res: Response,
  next: NextFunction
) => {
  if (err instanceof CustomError) {
    return res.status(err.statusCode).send({ errors: err.serializeErrors() });
  }
  console.error(err);
  res.status(400).send({ errors: [{ message: 'Something went wrong' }] });
};
```

### CustomError

* Create CustomError Abstract class(subclass of Error) with serializeErrors method and statusCode property
* Abstract class: is a restricted class that cannot be used to create objects (to access it, it must be inherited from another class)
* abstract property to make it as compulsory property in subclass

```ts
// custom-error.ts in common/src/errors
export abstract class CustomError extends Error {
  abstract statusCode: number;

  constructor(message: string) {
    super(message);

    Object.setPrototypeOf(this, CustomError.prototype);
  }

  abstract serializeErrors(): { message: string; field?: string }[];
}

```

```ts
// not-authorized-error.ts in common/src/errors
import { CustomError } from './custom-error';

export class NotAuthorizedError extends CustomError {
  statusCode = 401;

  constructor() {
    super('Not Authorized');

    Object.setPrototypeOf(this, NotAuthorizedError.prototype);
  }

  serializeErrors() {
    return [{ message: 'Not Authorized' }];
  }
}
```