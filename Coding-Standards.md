# Coding Standards

A great programmer writes code in a certain 'style' that is clear and well-defined. This 'style' is kind of like a set of guidelines that optimizes your code. These are coding standards.

Every company has its own standards and preferences, but it's important that the programmers all use the same coding standards. This way it's way easier to work together, ask someone for help, and it just looks more professional in general.

The benefits of coding standards include (but are not limited to):
- Your ode is easier to read and maintain
- Collaboration is way easier
- Saves a lot of time (and time = money)
- Makes the code less complicated

## My coding standards

### Resetting
This is at the top of all of the stylesheets we've ever written. It's like priming your canvas for a beautiful painting.

```css
*,
*::after,
*::before {
    box-sizing: border-box;
}

* {
    margin: 0;
    padding: 0;
}
```

### CSS Comments
At the start of every big chunk of code that belongs together, we use a big comment that looks something like this:

```css
/*
###############
          GENERAL STYLING
###############
*/
```

We also tend to leave smaller comments when the CSS is getting too complicated.


### CSS Variables
We like to create variables for as much CSS as possible. This includes all of the colors, but also box-shadow values, animations, whatever you can think of. As long as we think we'll be using it more than once, it should be stored within a variable. These variables are stored within the root of the stylesheet, as you can see right here:

```css
:root {
    --header-color: #ffffff70;
    --form-shadow: .2em .2em .4em rgba(0, 75, 136, 0.842);
    --shake: shake 0.2s ease-in-out 0s 2;
}
```

### Thematic Order
I like to order my styles a certain way. I don't keep very strict rules for myself, but I always try to do it like this:
1. Display
2. Positioning
3. Sizing of the element
4. Margin/Padding
5. Left/Top/Bottom/Right 
6. Background-anything: size, position, color...
7. Borders, shadows, etc.
8. Font-stuff
9. Animation, transition

There's probably a lot of things that didn't get covered by this list, but this is just a tool to help ourselves find some coherence in our CSS.

```css
button {
    position: absolute;
    width: 60%;
    padding: 1em 3em 1em 3em;

    transform: translate(-50%, -50%);
    left: 50%;
    bottom: 2%;

    background: linear-gradient(var(--pink), var(--blue));
    background-size: 200% 200%;
    background-position: left top;

    box-shadow: 0 .2em .3em rgba(var(--shadow_color));
    border-radius: 2em;
    border: none;
    
    font-size: 1.3em;
    color: white;
    font-weight: 600;
}
```



### Beautify
We use Beautify as a formatter.

### Clear Names
Last but not least, it's important to name your variables, functions, classes, id's etc. clearly. This way, when you come back from Christmas break, you aren't faces with code that looks like a language you've never seen before.
