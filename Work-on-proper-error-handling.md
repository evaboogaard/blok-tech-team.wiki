# Error Handling

## What is error handling and why should you use it?
Bug fixing is quite difficult and sometimes it can take a long time to find and fix the error, but error handling can help you with that. Error handling helps you to find the errors and helps you to solve the found errors as soon as possible. This is not something you should necessarily use, but it saves you a lot of time and frustration if you do use error handling in your code.


## Types of errors
All errors can be divided into two categories: operational errors and programmer errors. With an operational error, errors are expected in the Node.js runtime. This does not mean that the application itself contains bugs. Think of an operational error such as an invalid user input or an error when connecting to the server. 
Programmer errors arise from poorly written code, so the fault lies with the programmer. Examples are an asynchronous function without a callback or incorrect parameters passed to a function.

It is important to know the difference between these two types of errors, because then you don't have to bring your application down unnecessarily. Suppose an operational error occurs because the user has given an invalid input, it is very inconvenient to restart the whole application. On the other hand, if a programmer error occurs, there is no point in keeping the app running with a bug. In that case it is better to take the application offline for a while to fix the bug.


## How do you apply error handling?

### Error objects
The first thing you need to know about error handling are error objects. Here is an example of what such an error object might look like:
```
throw new Error ('Something went wrong')
```
With an error object, two things happen; an error object is created and then called (throw). Creating this object is done with ```new Error ('Something went wrong')```. ```new``` is the keyword for a new error object, ```Error``` is the name you give the error object (you can think of a suitable name for this yourself) and ```('Something went wrong')``` is the message that appears in the console log when the error occurs.
Now that the error object has been created, we can send it by using ```throw```. The throw keyword causes the program to stop and the errormessage to be sent to the console log.


### Callbacks
When you call a function in another function, it's called a callback. So callbacks actually form connections between different functions. For example, callbacks look like this:
```
function one(call_two){
  console.log("Step 1 is compplete, call step 2");
  call_two();
}

function two() {
  console.log("Step two");
}

one(two);
```
If you keep using callbacks to make connections between functions, you can create a so-called "callback hell". When you get into a callback hell, there are so many callbacks that you lose the overview and the structure of your code. The solution to this are promises.

### Promises
A promise is a JavaScript object with a value that will be used in the future, which allows us to make asynchronous code work as synchronous code. Promises work like a chain reaction, where one action is executed, then the next, etc. This is very useful, because then you can immediately see where the error occurs. In synchronous code you can use try/catch, but in asynchronous code you can better use promises. Here is an example of a promise: 
```
function doSomething1() {
    return Promise.resolve('Do some stuff');
}

function doSomething2(){
    // ...
}

doSomething1()
  .then(doSomething2)
  .catch(err => console.error(err))
  .finally {
    console.log("code will always run, regardless of whether it was succesfull or not")
  }
```


### Async/await
Nowadays async/await in combination with try/catch is used more often instead of promises. This is because it looks clearer and nowadays it is recommended to handle error handling this way. Below you'll see the same code as written above at promises, but as you may have noticed, the code written with async/await and try/catch is much shorter and easier to read.

```
async function doSomething1(){
  try{
    await doSomething2()
  } catch (error) {
    console.log("An error has occurred", error)
  } finally {
    console.log("code will always run, regardless of whether it was succesfull or not")
  }
```

## Conclusion
There are many ways to work on proper error handling, I have explained the three most important ones; callbacks, promises and async/await functions. All three are fine to use but if you are going to work on a large project, you want to write your code as short and as clear as possible. For that you can best use async/await functions in combination with try/catch/finally.



## Error handling in the Dinder application
In Dinder, we used async/await functions along with try/catch, for the reasons mentioned earlier. This is how we applied error handling in practice:

![image](https://user-images.githubusercontent.com/54938035/162036599-3d5b8461-96d6-434f-aac5-744bcb7991be.png)




## Sources
https://sematext.com/blog/node-js-error-handling/

https://www.geeksforgeeks.org/how-to-handle-errors-in-node-js/#:~:text=Error%20handling%20is%20a%20mandatory%20step%20in%20application,because%20their%20behavior%20may%20vary%2C%20unlike%20synchronous%20functions.

https://stackify.com/node-js-error-handling/

https://nodejs.dev/learn/error-handling-in-nodejs

https://www.youtube.com/watch?v=pt_cwna0r0s

https://www.youtube.com/watch?v=ZYb_ZU8LNxs

## Author
Written by [Pip Harsveld](https://github.com/PipHarsveld)