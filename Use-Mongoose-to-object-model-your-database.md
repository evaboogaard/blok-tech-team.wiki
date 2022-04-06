## Mongoose

During my individual project I did not use Mongoose. So for me it is new to work with schemas and validation. First I'm going to look at what exactly Mongoose is:

Mongoose is what's known as an ODM, Object Document Mapper. What it really means is that it's a way for us to write javascript inside of our javascript files like express files and that javascript code will interact with our database.
It's basically a javascript layer on top of MongoDB and it adds some extra fancy things (special methods that makes it easier on us) in that.

## Our mongoose schemas

Everything with mongoose starts with a schema. A schema is a configuration object for a model. In a schema you specify which properties the documents will get that are stored in MongoDB. For our app we have created the following schemas:

1. Restaurant

This is the schema for the restaurants that are stored in the database. The user cannot add or change anything here. We add or modify the restaurants in the database ourselves. Validation is therefore not necessary because we have full control over the data. However, in the schema we have stated which data types will be included, this is necessary for the app to work correctly. In this case all types are strings.

Code:<br>
![Schermafbeelding 2022-04-06 om 16 30 11](https://user-images.githubusercontent.com/94384526/162026265-8a7444ee-65ce-4a3c-8502-0bd6c5a5e5bf.png)

Stored data:<br>
![Schermafbeelding 2022-04-06 om 18 47 30](https://user-images.githubusercontent.com/94384526/162026111-2376c7ac-7a5e-4cd6-bef5-a9d79b0eb031.png)

2. User

This schema was created for the users of our app. The data is retrieved from a form and then sent to the database. For this schema we have used validators to make sure the data is stored correctly. We have used the following validators:
* required, these fields are required
* trim, white space before and after text are removed
* minLength, the minimum number of characters
* maxLength, the maximum number of characters

A default is also included with accountCreated. This ensures that a date is automatically included when creating a user.

Code:<br>
![Schermafbeelding 2022-04-06 om 16 30 25](https://user-images.githubusercontent.com/94384526/162027421-2a74d4d9-f8a9-44e4-bdab-07502f8a09d9.png)

Stored data:<br>
![Schermafbeelding 2022-04-06 om 18 57 53](https://user-images.githubusercontent.com/94384526/162027951-0f93105b-68d7-41c5-91c9-d7031cd7a5d0.png)

There are also a number of other validators you can use:
* lowercase, ensures that the input is stored in lower case
* uppercase, ensures that the input is stored in upper case
* enum, checks whether the input is equal to one of the values in an array

It is also possible to create custom validators, we have done this for example with email. It is not possible to register the same email twice.

## Author
Max van Liempdt


