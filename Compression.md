Adding compression to our Express application will encode information into a smaller size than it originally was.

Cons:

* Decreases the bandwith usage of an application
* And providing faster download speed for clients

How to install:

1. npm install compression (in the terminal)

2. require the package in index.js --->   const compression = require('compression');

3. app.use(compression());

4. Determine from which threshold and level you want your files to be compressed.
<img width="887" alt="middleware compression" src="https://prnt.sc/BrfGL9x181za">

