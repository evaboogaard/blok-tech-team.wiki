# Component

## Pre- & Post-Processing
### SASS
We used SASS as a post-processor. The fun part of using SCSS is the nesting of different elements. It's a lot more clear when working in a team which elements are called upon by certain selectors. We divided our SCSS files into different components so it's easier to understand. All of the different SCSS components are sent into our main.css file, which means the browser doesn't have to load all of the different files. This results into better performance.

Our file structure looks like this:

***

<img width="159" alt="Schermafbeelding 2022-04-04 om 15 21 23" src="https://user-images.githubusercontent.com/94062754/161552973-2f897dc3-dff7-47de-80f6-c0532ac9a462.png">


***


We load all of the SCSS component files into the main.scss file like this:
```scss
@import "welcome", "account", "card", "forms", "header", "likes", "nav", "filter", "delete";
```


SCSS and CSS work a little different. For example, using variables used to be like this:
```css
:root {
  --background: linear-gradient(#dfe9f2, #97a8bb);
  --nav-color: #ccd8e6;
  --button-color: #637c98;
  --input-color: white;
  --light-color: rgba(255, 255, 255, 0.3);
  --like-dislike-buttons: #eff2f5;
  --dark-shadow-color: rgba(0, 0, 0, 0.589);
  --light-shadow-color: rgba(0, 0, 0, 0.356);
  --primary-font-color: #637c98;
  --emphasized-font-color: #304d6e;
  --secondary-font-color: #707070;
  --button-shadow: 0 0.2em 0.5em var(--light-shadow-color);
  --shake: shake 0.2s ease-in-out 0s 2;
  --err-color: #b30000;
}
```


But now has to be written like this:
```scss
$background: linear-gradient(#dfe9f2, #97a8bb);
$nav-color: #ccd8e6;
$button-color: #637c98;
$input-color: white;
$light-color: rgba(255, 255, 255, .3);
$like-dislike-buttons: #eff2f5;
$dark-shadow-color: rgba(0, 0, 0, 0.589);
$light-shadow-color: rgba(0, 0, 0, 0.356);
$primary-font-color: #637c98;
$emphasized-font-color: #304d6e;
$secondary-font-color: #707070;
$button-shadow: 0 0.2em 0.5em var(--light-shadow-color);
$shake: shake 0.2s ease-in-out 0s 2;
$err-color: rgb(179, 0, 0);


:root {
  --background: #{$background};
  --nav-color: #{$nav-color};
  --button-color: #{$button-color};
  --input-color: #{$input-color};
  --light-color: #{$light-color};
  --like-dislike-buttons: #{$like-dislike-buttons};
  --dark-shadow-color: #{$dark-shadow-color};
  --light-shadow-color: #{$light-shadow-color};
  --primary-font-color: #{$primary-font-color};
  --emphasized-font-color: #{$emphasized-font-color};
  --secondary-font-color: #{$secondary-font-color};
  --button-shadow: #{$button-shadow};
  --shake: #{$shake};
  --err-color: #{$err-color};
}
```



## Progressive Enhancement
![image](https://user-images.githubusercontent.com/94062754/162181701-33eb8437-bb77-4577-b455-2b5e7f39dde9.png)

Progressive Enhancement enhances the client-side experience. It means that even when JavaScript is turned off, the website should still work. The HTML framework has to work well.

This is why we required all of the input fields in the HTML, so JavaScript isn't necessary for the form to work.


```html
      <form action="/createaccount" id="register" method="POST">
        <fieldset>
          <label for="fname">First name</label>
          <input type="fname" id="fname" name="fname" placeholder="Enter Name" value="" required>
        </fieldset>

        <fieldset>
          <label for="lname">Last name</label>
          <input type="lname" id="lname" name="lname" placeholder="Enter Name" value="" required>
        </fieldset>

        <fieldset>
          <label for="email">Email</label>
          <input type="email" id="email" name="email" placeholder="Enter Email" value="" required>   
        </fieldset>

        <fieldset>
          <label for="password">Password</label>
          <input type="password" id="password" name="password" placeholder="Create Password" value="" required>
        </fieldset>

        <fieldset>
          <label for="password2">Confirm Password</label>
          <input type="password" id="password2" name="password2" placeholder="Confirm Password" value="" required>
        </fieldset>

        <div id="error"></div>
        
        <button type="submit" form="register">
          Create Account
        </button>
        
      </form>
```

That's nice and all, but we actually want some Progressive Enhancement, which means we're going to use JavaScript. Firstly, we're going to 'unrequire' all of the input fields. We want to create custom error messages on our own conditions and that doesn't work when HTML is requiring input, because HTML requirements override our JavaScript code.

```javascript
const unrequire = () => {
	document.getElementById("fname").removeAttribute("required");
	document.getElementById("lname").removeAttribute("required");
	document.getElementById("email").removeAttribute("required");
	document.getElementById("password").removeAttribute("required");
	document.getElementById("password2").removeAttribute("required");
}

unrequire();
```
Now that we fixed this, we can create our own conditions! Yay! There are many different ways to use Progressive Enhancement in a form, here are the ways we implemented it.

### Empty Input
When the user tries to submit the form while there are still some empty fields left, JavaScript will send a message that says 'empty input'. The input fields all get a class assigned to them, which created a red outline and box shadow. There's also a little shake animation that lets the user know where the error is.

***

<img width="310" alt="Schermafbeelding 2022-04-07 om 12 40 25" src="https://user-images.githubusercontent.com/94062754/162181246-b0f39f02-057a-46ef-9db4-15f373d74faa.png">

***



### Unmatching passwords
Submitting a form where the passwords don't match shouldn't be possible, which is why JavaScript sends a message to the user that says 'Match passwords'.

***

<img width="306" alt="Schermafbeelding 2022-04-07 om 12 40 58" src="https://user-images.githubusercontent.com/94062754/162181346-5b7fc8b1-8937-44f5-9996-8d9ef8f5dbf1.png">

***

We also added progressive enhancement to the starting animation: when JS is supported, you click the start button and the other buttons will appear. We made the animation work when JS is turned off, you just can't click the start button.

## So, what did we learn today?
Progressive Enhancement comes in many shapes and sizes, but the most important thing for this project is: your feature has to work for a system that only supports HTML. You then enhance the feature by using CSS. You THEN enhance the feature even further with JavaScript. This way, everyone can enjoy your application and everyone is happy and no tears will ever flood again.



