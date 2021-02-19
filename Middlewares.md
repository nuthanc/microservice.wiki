### Middlewares

* Middleware functions are functions that have access to the request object (req), the response object (res), and the next middleware function in the application’s request-response cycle
* Middlewares in the App in **common/src/middlewares**
* Examples of middleware
```ts
// current-user.ts
import { Request, Response, NextFunction } from 'express';
import jwt from 'jsonwebtoken';

interface UserPayload {
  id: string;
  email: string;
}

// Making changes to existing Type definition
declare global {
  namespace Express {
    interface Request {
      currentUser?: UserPayload;
    }
  }
}

export const currentUser = (
  req: Request,
  res: Response,
  next: NextFunction
) => {
  if (!req.session?.jwt) {
    return next();
  }

  try {
    const payload = jwt.verify(
      req.session.jwt,
      process.env.JWT_KEY!
    ) as UserPayload;
    req.currentUser = payload;
  } catch (err) {}

  next();
};
```
```ts
// require-auth.ts
import { Request, Response, NextFunction } from 'express';
import { NotAuthorizedError } from '../errors/not-authorized-error';

export const requireAuth = (
  req: Request,
  res: Response,
  next: NextFunction
) => {
  if (!req.currentUser) {
    throw new NotAuthorizedError();
  }

  next();
};
```
* Use of middleware
```ts
// routes current-user.ts
import express from 'express';

import { currentUser } from '@rztickets/common';

const router = express.Router();

router.get('/api/users/currentuser', currentUser, (req, res) => {
  res.send({ currentUser: req.currentUser || null });
});

export { router as currentUserRouter };
```

### Error Handler middleware

* Only requirement for being error-handling middleware is having 4 arguments with the correct order
* Very important goal: Consistent error message
* Wire error-handler to index.ts of various services
* Then in signup.ts(auth service), throw an Error instead of sending the error as response(For consistent structured error response)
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