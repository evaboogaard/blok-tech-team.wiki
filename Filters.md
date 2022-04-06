## Filter
Max has been working on making the filter. This allows you to filter between your liked restaurants. You can filter by the following properties:
* Distance
* Number of stars
* Price

It is also possible to use a button to restore all filters so you can see all liked restaurants again.

![FireShot Capture 016 -  - dinderapp herokuapp com](https://user-images.githubusercontent.com/94384526/162057842-8abd9376-15e7-4b53-b627-a2bf7cc05562.png)
![FireShot Capture 017 -  - dinderapp herokuapp com](https://user-images.githubusercontent.com/94384526/162057985-f1cc6128-b81c-401a-b31d-8ea35a042a80.png)


## How was it made?

The app first searches for all restaurants that have been liked by the user. Then the app looks at what input is in the form with req.body. This input is used to find restaurants that meet these requirements. The restaurants are then reloaded on the like page.

![Schermafbeelding 2022-04-06 om 21 46 51](https://user-images.githubusercontent.com/94384526/162058887-ebd9c749-5357-4971-8e85-0fc37a0bda5e.png)

With client-side javascript, we let the filter slide in and out with an animation. This gives more of a feeling that you are using a real app and of course it looks nice. Through simple click eventListeners, we modify the css and add an animation to the filter.

![Schermafbeelding 2022-04-06 om 21 47 12](https://user-images.githubusercontent.com/94384526/162060124-d54e7359-caeb-49a4-85aa-ba08eca8d8a6.png)

