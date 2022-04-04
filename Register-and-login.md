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