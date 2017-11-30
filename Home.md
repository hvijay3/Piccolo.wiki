# Welcome to the Piccolo wiki!

The project uses Angular 4 and material design for front end and firebase for backend.

To load compodoc documentation run compodoc -s src/tsconfig.json on terminal.

This wiki provides front end ,back end and testing documentation with explanation.

This project is a basic clone of Instagram with features like 

### Signing up new user 

User validation is done based on valid gmail account as of now . Signing up creates a new user in the firebase backend.

### Authenticating user

Once the user sets up his credentials: user name and password. He can login to his profile using those credentials. Invalid credentials give an error.

### User privacy via user specific dashboards

To give privacy to user . user- specific data base is implemented. No other person can view your profile unless he is following you and you are following him. 

### CRUD operations like uploading an image , deleting an image from database.

Basic operations like uplading an image from your database and deleting it can be done.

### Image specific operations like commenting and giving likes , dislikes.

A user can share his/her opinions on an image . It can be his/her image or other person whom he is following. He can give a comment which will be dynamically retrieved from database , he can like and dislike an image and can see there counts.

### Social networking feature which involves making friends and sharing images.

A user can search profile of other people and can follow them or unfollow them. This makes the application more interesting
