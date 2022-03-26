# Performance

## Lazy Loading

Lazy loading is a technique that is used to make your website load faster. Without the use of lazy loading, all components of the website are loaded immediately which can take a lot of time, especially if it is a large website. With the use of lazy loading, all components that have this attribute are only loaded when the user is almost at the component. This will result in a faster interaction with the user and application. 

## Less HTTP requests and Compression

In a study by Yahoo, it has been found that 80% of the time that the website needs to load is due to the http requests. That is why it is important as a developer to take a good look at your code to see if all the code is really needed to run your website. If you can reduce the number of http requests it will improve the loading of the website a lot.

It would also help if you merge different files. With a large website you have many different files that of course also ensure that the website takes a little longer to load. This can be improved if you merge files using bundlers. Bundlers merge files and reduces white space. This of course does not make it easier to read, but it does ensure that the browser has to load fewer lines.

## Asynchronous loading 

CSS and JavaScript are often large files that contain many rules to run the website. But not all lines of code are always used immediately. This is of course because the user does not immediately see the entire site at a glance. This can be improved by using asynchronous loading. If the code is typed synchronously the browser will be read the code from top to bottom. This ensures that the files are not read any further if a piece of code takes some time to fully load. Typing your code asynchronously ensures that the code is read further when a piece of code takes longer to load.


## Sources
* https://filipvitas.medium.com/lazy-load-images-with-zero-javascript-2c5bcb691274
* http://expressjs.com/en/resources/middleware/compression.html