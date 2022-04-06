Pip created a swipe-feature, and implemented this into our team application. The feature contains liking/disliking restaurants, save the liked restaurants in the likes page and remove restaurants from this list.
In a matching app where users can create an account, the idea is that each user can see their own results and save them to their personal likes list. 


## Render home page
When rendering the home page, a search is made for the user with the same email address as the user who is currently active, this user is stored in ```currentUser```. Next, all restaurants in the restaurants collection are stored in ```allRestaurants```. 

Now the fun begins, I placed a filter on ```allRestaurants``` that looks for all restaurants whose restaurant id is not found in both the array liked and disliked of the current user. So this will be an array containing all restaurants that the user has not yet given an opinion on. I then store the first restaurant from this array in ```data```, and this data is then sent along with the rendering of the home page.

**Restaurant collection in database:**

![image](https://user-images.githubusercontent.com/54938035/162040083-76813ebf-4f91-4509-b910-750340215a9d.png)

![image](https://user-images.githubusercontent.com/54938035/162043893-0a832e63-041d-42cf-b594-307663511b77.png)


## User (dis)likes
When creating a new account, two empty arrays are sent to the database; ```liked``` and ```disliked```. This is done by the userschema:

![image](https://user-images.githubusercontent.com/54938035/162044050-da8ae7a9-1672-4d1e-b088-2e1a4d383b81.png)

Then when the user creates an account this is what is stored in the database:

![image](https://user-images.githubusercontent.com/54938035/162042639-cf99f0d5-172a-47cb-9419-8ba579b38118.png)

If the user gives a restaurant a like, it searches for the current user based on their email address. Then the restaurant id of the restaurant the user swiped on, is added to the current user's ```liked``` array.

![image](https://user-images.githubusercontent.com/54938035/162047634-6449af61-8acf-41da-88cd-89c88bf88674.png)


When disliking, the same thing happens as when liking, only now the array disliked is updated.

![image](https://user-images.githubusercontent.com/54938035/162047676-3b82f39d-f3bb-4041-b2ea-7f8a50e9e3c1.png)

## Render likes page with all liked restaurants
To show all the restaurants that the user has liked, almost the same code is executed as when rendering the homepage. Instead of filtering for all restaurants that are not in the liked array and not in the disliked array, we instead look for all restaurants that are in the liked array. Then we render the liked page and pass in an array with all the restaurants found.

![image](https://user-images.githubusercontent.com/54938035/162048151-8e121721-3e98-43aa-ba61-bd13c7c339b9.png)



