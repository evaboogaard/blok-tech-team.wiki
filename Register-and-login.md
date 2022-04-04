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
