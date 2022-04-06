Pip created a swipe-feature, and implemented this into our team application. The feature contains liking/disliking restaurants, save the liked restaurants in the likes page and remove restaurants from this list.
In a matching app where users can create an account, the idea is that each user can see their own results and save them to their personal likes list. 


## Render home page
When rendering the home page, a search is made for the user with the same email address as the user who is currently active, this user is stored in ```currentUser```. Next, all restaurants in the restaurants collection are stored in ```allRestaurants```. 

Now the fun begins, I placed a filter on ```allRestaurants``` that looks for all restaurants whose restaurant id is not found in both the array liked and disliked of the current user. So this will be an array containing all restaurants that the user has not yet given an opinion on. I then store the first restaurant from this array in ```data```, and this data is then sent along with the rendering of the home page.

**Restaurant collection in database:**

![image](https://user-images.githubusercontent.com/54938035/162040083-76813ebf-4f91-4509-b910-750340215a9d.png)

**User collection in database:**


![image](https://user-images.githubusercontent.com/54938035/162039532-8a94308c-9b62-47d3-b271-bea43eb0f787.png)


When creating a new account, two empty arrays are sent to the database; liked and disliked.

