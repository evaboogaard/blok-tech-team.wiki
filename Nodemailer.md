# Nodemailer

Nodemailer is a module for node.js applications that - you won't believe it- can send e-mails. For example: you could send the user an e-mail when they register, but also when they forgot their password and the world around them is crumbling down. 

For this project, we decided a registration e-mail sounded neat enough. It's useful as feedback to the user, but also to explain a little bit about the application.

Installing nodemailer is as easy as it gets with node packages, you simply put the following code in your CLI and let it do the work for you.

```javascript
npm install nodemailer
```

Of course you'll have to require nodemailer in your file:

```javascript
const nodemailer = require("nodemailer");
```


## How to use it

The holy grail of nodemailing - the nodemailer website - has some great documentation on how to implement nodemailer in your application. They have this code on the website, which only needs a little finetuning for it to work.

```javascript
"use strict";
const nodemailer = require("nodemailer");

// async..await is not allowed in global scope, must use a wrapper
async function main() {
  // Generate test SMTP service account from ethereal.email
  // Only needed if you don't have a real mail account for testing
  let testAccount = await nodemailer.createTestAccount();

  // create reusable transporter object using the default SMTP transport
  let transporter = nodemailer.createTransport({
    host: "smtp.ethereal.email",
    port: 587,
    secure: false, // true for 465, false for other ports
    auth: {
      user: testAccount.user, // generated ethereal user
      pass: testAccount.pass, // generated ethereal password
    },
  });

  // send mail with defined transport object
  let info = await transporter.sendMail({
    from: '"Fred Foo 👻" <foo@example.com>', // sender address
    to: "bar@example.com, baz@example.com", // list of receivers
    subject: "Hello ✔", // Subject line
    text: "Hello world?", // plain text body
    html: "<b>Hello world?</b>", // html body
  });

  console.log("Message sent: %s", info.messageId);
  // Message sent: <b658f8ca-6296-ccf4-8306-87d57a0b4321@example.com>

  // Preview only available when sending through an Ethereal account
  console.log("Preview URL: %s", nodemailer.getTestMessageUrl(info));
  // Preview URL: https://ethereal.email/message/WaQKMgKddxQDoou...
}

main().catch(console.error);
```

The comments they put above every piece of code are a big help for an idiot like me. So thanks, nodemailer, we appreciate it.

Of course, copy-pasting the code isn't how we do things here, we had to create a way to send the e-mail when the user creates their account. This means we're going to implement this nodemailer code into the /createaccount post request.

Weirdly enough, this meant a lot of code could be deleted. In our 'else' statement within the user.save, we put the following code:

```javascript
let transporter = nodemailer.createTransport({
                service: "hotmail",
                auth: {
                  user: "dinder.co@hotmail.com",
                  pass: "dinder420",
                },
              });
            
              transporter.sendMail({
                from: '"Dinder" <dinder.co@hotmail.com>', // sender
                to: user.email, // receiver
                subject: "Welcome to Dinder🍽!", // subject
                text: "Hi " + user.fname + " " + user.lname + ", welcome to Dinder!", // body
              });
```

This way, the user will get an e-mail that welcomes them to our application once they create their account. Cool stuff. Thanks for reading.


## Sources
- https://nodemailer.com/about/
- https://www.youtube.com/watch?v=CrdMFZIYoEY&ab_channel=RandomCoder

## Author
Eva Boogaard