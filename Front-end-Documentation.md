# [Signup](#Signup)

<a href="https://github.com/hvijay3/Piccolo/wiki/Front-end-Documentation/#Signup">Foo</a>

# [Login](#Login)

# [Set User name](#Set_User)

# [Home](#Home)

## [Imagelist](##imagelist)

## [Upload](##Upload)

## [Search User](##Search_User)

## [Follow user](##Follow)

# [Image](#Image)

## [Comment](#Comment)

## [Like](##Like)

## [Dislike](##Dislike)

## [Delete](##Delete)



#Signup
Input Field:  email, password

email: required, min length 70 ,'@gmail.com' required

Password: required, min length 6

If input not according to requirements then buttons will be in disabled mode.

If there is already an existing account. It will display an error : "Account already exist. Please create a new one"

If sign up is successful, the input data will be stored in firebase backed( NOSQL Database) and the page will be redirected to Login component.

# [[Login|Front end Documentation]]

Input Field: email, password. If log in failure, a red error message will be displayed on the screen. If log in successfully, then user will be navigated to the user's homepage.

# Set Username

If a new user logs in then he has to set his username. This username will be used to search people.

# Home page
There will be a navigation bar at the top which will have multiple options enabled once you login. 

An imagelist option to render the page of image list . To display your images

An upload link to upload image in your database

Search user textbox to search other users using the application.

Logout option to log out of application

## Upload 

A user can upload an image through this link. It shows the upload progress . Once upload is successsfull. He get's redirected to image list.

##  Search User

Input Field: friend's username If friend's username searched is in the database, the page will show the user's home page. But before you can see his database you need to follow him.

##  Follow a user

When search completed, there will be a user information dashboard on the left of the browser window. And there will be a follow button if you have not followed this person. You can click this button to follow this person.

# Image
Input Field: Image list contain a list of images. If a user clicks on a particular image . He will be redirected to a image component. He can then :


## Comment
A user can comment on the image . A list of comments is retrieved which displays.all comments given on the image with author name and date of comment. 

## Like
There is a heart icon on the image which you can click to like an image.

## Dislike 
A user can also dislike an image by clicking on this button.

## Delete

Clicking on button will delete the image from database.


