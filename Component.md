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