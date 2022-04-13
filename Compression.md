Adding compression to our Express application will encode information into a smaller size than it originally was.

Pros:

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

## Options for compression
### ZLib
There is also a different compression method usable in NodeJS. This Compressions methodes is called zlib. This compression method is more difficult to operate. It uses Gzip, Deflate/inflate and Brotli to compress.

To access it you have to

```
npm install zlib
```

The compression and decompression are built around the Node.js Streams API

Require it in your app.js

```
const zlib = require('zlib');
```

With this npm package there are 3 pro's:

* Memory usage tuning
* You can compress HTTP requests and responses
* Threadpool usage and performance considerations

# Conclusion

If you use a Compression method for your application you can increase the performance of your application. This will increase the usability for users and also decrease the payload size in data which is served to the users, do this.

# Sources
https://nodejs.org/api/zlib.html
https://www.youtube.com/watch?v=jZ6x5Ab7Bgc
https://www.npmjs.com/package/compression

# Author
Daniël Vink