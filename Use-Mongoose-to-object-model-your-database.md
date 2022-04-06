# Mongoose

During my individual project I did not use Mongoose. So for me it is new to work with schemas and validation. First I'm going to look at what exactly Mongoose is:

Mongoose is what's known as an ODM, Object Document Mapper. What it really means is that it's a way for us to write javascript inside of our javascript files like express files and that javascript code will interact with our database.
It's basically a javascript layer on top of MongoDB and it adds some extra fancy things (special methods that makes it easier on us) in that.

## Our mongoose schemas

Everything with mongoose starts with a schema. A schema is a configuration object for a model. In a schema you specify which properties the documents will get that are stored in MongoDB. For our app we have created the following schemas:

1. Restaurant

This is the schema for the restaurants that are stored in the database. The user cannot add or change anything here. We add or modify the restaurants in the database ourselves. Validation is therefore not necessary because we have full control over the data. However, in the schema we have stated which data types will be included, this is necessary for the app to work correctly. In this case all types are strings.

