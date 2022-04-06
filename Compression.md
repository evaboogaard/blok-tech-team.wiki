Adding compression to our Express application will encode information into a smaller size than it originally was.

Cons:

* Decreases the bandwith usage of an application
* And providing faster download speed for clients

How to install:

1. npm install compression (in the terminal)

2. require the package in index.js    
```
const compression = require('compression');
```
3. Use the middleware
```
app.use(compression());
```
4. Determine from which threshold and level you want your files to be compressed.
```
app.use(compression({
  level: 6, // You can choose from level 0-9. 6 is best for processor usage optimalisation
  threshold: 0 // Makes every file from 0KB compress.
})
)
```
You can check if it worked:

1. Press F12
2. Check network
3. Check headers here you can see encoding: gzip.

# Sources
https://www.youtube.com/watch?v=jZ6x5Ab7Bgc
https://www.npmjs.com/package/compression

# Made by Daniël Vink