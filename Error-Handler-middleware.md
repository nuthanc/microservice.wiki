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