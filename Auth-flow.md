### Auth flow

* From React App(client Next) send email and password while Signing Up
* In Auth service
  * Does a User with this email already exist?(Checking with db) If so, respond with error
  * Can't store passwords in plain text! Hash the password entered
  * Create a new User and save them to MongoDB
  * User is now considered to be logged in. Send them a cookie/jwt/something as Response