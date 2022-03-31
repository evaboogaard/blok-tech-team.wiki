## Mongoose
Mongoose is a Node.js-based Object Data Modeling (ODM) library for MongoDB. It is akin to an Object Relational Mapper (ORM) such as SQLAlchemy for traditional SQL databases. The problem that Mongoose aims to solve is allowing developers to enforce a specific schema at the application layer. In addition to enforcing a schema, Mongoose also offers a variety of hooks, model validation, and other features aimed at making it easier to work with MongoDB.

### How to install
```
npm install mongoose
```

## Schema's
Everything in Mongoose starts with a Schema. Each schema maps to a MongoDB collection and defines the shape of the documents within that collection.
For our project we are also using mongoose schema's, for the restaurants and users.
```
const mongoose = require("mongoose");

const restaurantSchema = new mongoose.Schema({
	name: String,
	img: String,
	address: String,
	price: String,
	time: String,
	preference: String,
	stars: String,
	distance: String
});

module.exports = mongoose.model("restaurant", restaurantSchema);
```

## Validation


## Constructing better documents


Door: Max van Liempdt