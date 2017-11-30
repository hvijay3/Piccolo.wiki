
## Signup
Input Field:  email, password

email: required, min length 70 ,'@gmail.com' required

Password: required, min length 6

If input not according to requirements then buttons will be in disabled mode.

If there is already an existing account. It will display an error : "Account already exist. Please create a new one"

If sign up is successful, the input data will be stored in firebase backed( NOSQL Database) and the page will be redirected to Login component.
![Alt Text](https://github.com/hvijay3/Piccolo/blob/master/documentation/signup.gif)

## Login

Input Field: email, password. If log in failure, a red error message will be displayed on the screen. If log in successfully, then user will be navigated to the user's homepage.

![Alt Text](https://github.com/hvijay3/Piccolo/blob/master/documentation/Piccologif.gif)

##  Set Username

If a new user logs in then he has to set his username. This username will be used to search people.

##  Home page
There will be a navigation bar at the top which will have multiple options enabled once you login. 

An imagelist option to render the page of image list . To display your images

An upload link to upload image in your database

Search user textbox to search other users using the application.

Logout option to log out of application

### Upload 

A user can upload an image through this link. It shows the upload progress . Once upload is successsfull. He get's redirected to image list.

![Alt Text](https://github.com/hvijay3/Piccolo/blob/master/upload.gif)

###   Search User

Input Field: friend's username If friend's username searched is in the database, the page will show the user's home page. But before you can see his database you need to follow him.

###  Follow a user

When search completed, there will be a user information dashboard on the left of the browser window. And there will be a follow button if you have not followed this person. You can click this button to follow this person.

![Alt Text](https://github.com/hvijay3/Piccolo/blob/master/documentation/follow.gif)

##  Image
Input Field: Image list contain a list of images. If a user clicks on a particular image . He will be redirected to a image component. He can then :


###  Comment
A user can comment on the image . A list of comments is retrieved which displays.all comments given on the image with author name and date of comment. Whenever a user posts a new comment, the comments list is updated dynamically and user can see the latest comment without reloading the page.

![Alt Text](https://github.com/hvijay3/Piccolo/blob/master/documentation/comment.gif)

### Like
Users can like their own images or images of users they follow. An animated heart icon is provided as a like button.
Red heart indicates user has liked an image. Number of likes is displayed alongside the like icon indicating the
current count of likes. This count is updated dynamically as soon as the user likes or dislikes an image.

![Alt Text](https://github.com/hvijay3/Piccolo/blob/master/documentation/like.gif)


### Delete

Clicking on button will delete the image from database.

![Alt Text](https://github.com/hvijay3/Piccolo/blob/master/documentation/delete.gif)