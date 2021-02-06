### Models with TypeScript

* Diagram link: https://app.diagrams.net/#Uhttps%3A%2F%2Fraw.githubusercontent.com%2FStephenGrider%2Fmicroservices-casts%2Fmaster%2Fdiagrams%2F05%2F04.drawio
* D 4, 5, 6, 7
* TypeScript wants to make sure we are providing the correct properties while creating a User Document
* D 7: The properties that we pass to the User constructor don't necessarily match up with the properties available on a user
  * That is why we create UserDoc(Check at the end for code)
* A little trick while creating new User
* Any time we want to create a new User, we will call buildUser
* We are creating this function for Typescript to get involved
* Add a new method to the User model
```ts
userSchema.statics.build = (attrs: UserAttrs) => {
  return new User(attrs);
};
// this is how we add a custom function built into a model
//But when we try to use User.build() we still get this error
Property 'build' does not exist on type 'Model<Document>'
```
* To fix it we create UserModel interface

### What's that Angle Bracket For?

* Angular brackets are for generic syntax
* You can think them as functions of types
* When we call model with parenthesis
* UserDoc and UserModel can be seen as arguments to model
* They are types being provided to the function
* Command click on model to understand better
* UserModel is the return type of model

```ts
// User model file
import mongoose from 'mongoose';
import { Password } from '../services/password';

// An interface that describes the properties
// that are required to create a new User
interface UserAttrs {
  email: string;
  password: string;
}

// An interface that describes the properties 
// that a User Model has
interface UserModel extends mongoose.Model<UserDoc> {
  build(attrs: UserAttrs): UserDoc;
}

// An interface that describes the properties
// that a User Document has
interface UserDoc extends mongoose.Document {
  email: string;
  password: string;
}

const userSchema = new mongoose.Schema({
  email: {
    type: String,
    required: true,
  },
  password: {
    type: String,
    required: true,
  },
}, {
  toJSON: {
    transform(doc, ret) {
      ret.id = ret._id;
      delete ret._id;
      delete ret.password;
      delete ret.__v;
    }
  }
});

userSchema.pre('save', async function(done) {
  if(this.isModified('password')) {
    const hashed = await Password.toHash(this.get('password'));
    this.set('password', hashed);
  }
  done();
})

userSchema.statics.build = (attrs: UserAttrs) => {
  return new User(attrs);
};

const User = mongoose.model<UserDoc, UserModel>('User', userSchema);

export { User };
```