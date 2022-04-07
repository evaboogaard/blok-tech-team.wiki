Pip created a swipe-feature, and implemented this into our team application. The feature contains liking/disliking restaurants, save the liked restaurants in the likes page and remove restaurants from this list.
In a matching app where users can create an account, the idea is that each user can see their own results and save them to their personal likes list. 


## Render home page
When rendering the home page, a search is made for the user with the same email address as the user who is currently active, this user is stored in ```currentUser```. Next, all restaurants in the restaurants collection are stored in ```allRestaurants```. 

Now the fun begins, I placed a filter on ```allRestaurants``` that looks for all restaurants whose restaurant id is not found in both the array liked and disliked of the current user. So this will be an array containing all restaurants that the user has not yet given an opinion on. I then store the first restaurant from this array in ```data```, and this data is then sent along with the rendering of the home page.

```javascript
app.get("/home", ensureAuthenticated, async (req, res) => {
  try {
    const currentUser = await user.findOne({ email: req.user.email });
    const allRestaurants = await restaurant.find().lean().exec();

    const filteredRestaurants = allRestaurants.filter((restaurant) => {
      return (
        !currentUser.liked.includes(restaurant.id) &&
        !currentUser.disliked.includes(restaurant.id)
      );
    });

    const data = filteredRestaurants[0];
    res.render("home", { data: data });
  } catch (err) {
    console.error("Error loading homepage: " + err.message);
  }
});
```


**Restaurant collection in database:**

![image](https://user-images.githubusercontent.com/54938035/162040083-76813ebf-4f91-4509-b910-750340215a9d.png)


## User (dis)likes
When creating a new account, two empty arrays are sent to the database; ```liked``` and ```disliked```. This is done by the userschema:

```javascript
// Mongoose
const mongoose = require("mongoose");

// userschema
const userSchema = new mongoose.Schema({
  fname: {
    type: String,
    required: true,
    trim: true,
    minLength: [2, "Name is too short!"],
    maxLength: [100, "Name is too long!"],
  },
  lname: {
    type: String,
    required: true,
    trim: true,
    minLength: [2, "Name is too short!"],
    maxLength: [200, "Name is too long!"],
  },
  email: {
    type: String,
    required: true,
    trim: true,
    minLength: [2, "Email is too short!"]
  },
  password: {
    type: String,
    required: true,
  },
  liked: {
    type: Array,
    required: true,
  },
  disliked: {
    type: Array,
    required: true,
  },
  accountCreated: {
    type: Date,
    default: Date.now,
  },
});

module.exports = mongoose.model("User", userSchema);
```
Then when the user creates an account this is what is stored in the database:

![image](https://user-images.githubusercontent.com/54938035/162042639-cf99f0d5-172a-47cb-9419-8ba579b38118.png)

If the user gives a restaurant a like, it searches for the current user based on their email address. Then the restaurant id of the restaurant the user swiped on, is added to the current user's ```liked``` array.

```javascript
app.post("/like", ensureAuthenticated, async (req, res) => {
  try {
    await user.updateOne(
      { email: req.user.email },
      { $push: { liked: req.body.id } }
    );

    const currentUser = await user.findOne({ email: req.user.email });
    const allRestaurants = await restaurant.find().lean().exec();

    const filteredRestaurants = allRestaurants.filter((restaurant) => {
      return (
        !currentUser.liked.includes(restaurant.id) &&
        !currentUser.disliked.includes(restaurant.id)
      );
    });

    const data = await filteredRestaurants[0];
    res.render("home", { data: data });
  } catch (err) {
    console.error("Error on like: " + err.message);
  }
});
```


When disliking, the same thing happens as when liking, only now the array disliked is updated.

```javascript
app.post("/dislike", ensureAuthenticated, async (req, res) => {
  try {
    await user.updateOne(
      { email: req.user.email },
      { $push: { disliked: req.body.id } }
    );

    const currentUser = await user.findOne({ email: req.user.email });
    const allRestaurants = await restaurant.find().lean().exec();

    const filteredRestaurants = allRestaurants.filter((restaurant) => {
      return (
        !currentUser.liked.includes(restaurant.id) &&
        !currentUser.disliked.includes(restaurant.id)
      );
    });

    const data = await filteredRestaurants[0];
    res.render("home", { data: data });
  } catch (err) {
    console.error("Error on dislike: " + err.message);
  }
});
```

![image](https://user-images.githubusercontent.com/54938035/162059268-d45a89e9-467c-4ecb-a5f7-e7ef55bc11b7.png)


## Render likes page with all liked restaurants
To show all the restaurants that the user has liked, almost the same code is executed as when rendering the homepage. Instead of filtering for all restaurants that are not in the liked array and not in the disliked array, we instead look for all restaurants that are in the liked array. Then we render the liked page and pass in an array with all the restaurants found.

```javascript
app.get("/likes", ensureAuthenticated, async (req, res) => {
  try {
    const currentUser = await user.findOne({ email: req.user.email });
    const allRestaurants = await restaurant.find().lean().exec();

    const likedRestaurants = allRestaurants.filter((restaurant) => {
      return currentUser.liked.includes(restaurant.id);
    });
    res.render("likes", { data: likedRestaurants });
  } catch (err) {
    console.error("Error loading likes: " + err.message);
  }
});
```


## Remove restaurants from likes
If the user changes his mind and would have preferred to dislike a restaurant that he has given a like, he can remove it from the likes list. First the restaurant id is removed from the liked array and then pushed into the disliked array. This ensures that the restaurant does not return to the stack.

```javascript
app.post("/remove", ensureAuthenticated, async (req, res) => {
  try {
    // Remove restaurantid from liked
    await user.updateOne(
      { email: req.user.email },
      { $pull: { liked: req.body.id } }
    );

    // Add restaurantid to disliked
    await user.updateOne(
      { email: req.user.email },
      { $push: { disliked: req.body.id } }
    );

    const currentUser = await user.findOne({ email: req.user.email });
    const allRestaurants = await restaurant.find().lean().exec();

    const likedRestaurants = allRestaurants.filter((restaurant) => {
      return currentUser.liked.includes(restaurant.id);
    });

    res.render("likes", { data: likedRestaurants });
  } catch (err) {
    console.error("Error remove restaurant: " + err.message);
  }
});
```





