# User feature

Eva, Daniël and Anneke all created a user-feature. We implemented this into our team application. The feature contains a create account, login, logout and delete function.

We created a user schema using mongoose that looks like this:

```javascript
const userSchema = new mongoose.Schema({
    fname: {
        type: String,
        required: true
    },
    lname: {
        type: String,
        required: true
    },
    email:{
        type: String,
        required: true
    },
    password:{
        type: String,
        required: true
    },
    liked:{
        type: Array,
        required: true
    },
    disliked:{
        type: Array,
        required: true
    }
})
```

This is the schema that's connected to our MongoDB database.

When the user creates their account, this is what's saved in the database. We used hashing for the passwords so the data is stored safely.

<img width="887" alt="Schermafbeelding 2022-04-04 om 15 59 42" src="https://user-images.githubusercontent.com/94062754/161560330-b67b125a-951c-489a-902d-b47527e2b907.png">

By finding the user by their e-mail address, we can manipulate this user data - which means we can delete or update a user. Using sessions we can log a user in or out.

We used passport to write a user into a session and log them in.`
```javascript
const LocalStrategy = require("passport-local").Strategy;

const bcrypt = require("bcrypt");

// Load user model

const User = require("../models/user");

module.exports = function (passport) {
  passport.use(
    new LocalStrategy({ usernameField: "email" }, (email, password, done) => {
      // Match user
      User.findOne({
        email: email,
      }).then((user) => {
        if (!user) {
          return done(null, false, { message: "That email is not registered" });
        }

        // Match password
        bcrypt.compare(password, user.password, (err, isMatch) => {
          if (err) throw err;
          if (isMatch) {
            return done(null, user);
          } else {
            return done(null, false, { message: "Password incorrect" });
          }
        });
      });
    })
  );

  passport.serializeUser((user, done) => {
    done(null, user.id);
  });

  passport.deserializeUser((id, done) => {
    User.findById(id, (err, user) => {
      done(err, user);
    });
  });
};
```
We did this by using the passport-local package manager. 

For a user to get into a session they have to be authenticated. When a use logs in they get authenticated. This works together with the auth file

```javascript
module.exports = {
    ensureAuthenticated: function(req, res, next) {
      if (req.isAuthenticated()) {
        return next();
      }
      res.redirect('/login');
    },
    forwardAuthenticated: function(req, res, next) {
      if (!req.isAuthenticated()) {
        return next();
      }
      res.redirect('/home');      
    }
  };
```
The authentication file has then to be required in the index.js to be used in your routing. You also have to make a new constante when putting your routes in a different folder.