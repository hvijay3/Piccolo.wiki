## AuthenticationService

This service authenticates the user whether the credential Provided are valid or not.
Method Involved 


### createAccount : Creates a account for new user. User has to provide his mail id and password

Returns : any 

parameters [ name : user , type : User ]

 `createAccount(user: User ) {`
    `return this.afAuth.auth.createUserWithEmailAndPassword(user.email, user.password);`
  `}`

### authUser: Authenticates a user
Returns : any

### login : Logs in a user to his dashboard
` login(user: User) {`
    `return this.afAuth.auth.signInWithEmailAndPassword(user.email, user.password);`
  `}`

### logout : Logs out a user from his profile.
`logout() {`
    `return this.afAuth.auth.signOut();`
  `}`
 
## AuthenticationGuard

Authentication Guard prevents a logged in user to redirect to another url.
`@Injectable()`
`export class AuthenticationGuard implements CanActivate {`
    `user: Observable<firebase.User>;`

    `constructor(private afAuth: AngularFireAuth, private router: Router) {`
        `this.user = afAuth.authState;`
    `}`

    `canActivate(route: ActivatedRouteSnapshot, state: RouterStateSnapshot) {`
        `return this.user.map((auth) => {`
            `if (!auth) {`
                `this.router.navigateByUrl('/login');`
                `return false;`
            `}`
            `return true;`
        `}).take(1);`
    `}`
`}`

## ImageService

Image service helps in retrieval of images. Providing logged in user name. 

Methods in this service:

### getComments : retrieve comments from firebase.

  getComments(key: string): Observable<Comment[]> {
    return this.dbService.list('comments/' + key);
  }

### getFollowees : retrieve followers from backend. 

`  getFollowees(): Observable<FollowList[]> {`
    `return this.dbService.list('followList/' + this.userId + '/');`
  `}`

### getImage : get image from firebase.

`  getImage(key: string) {`
    `return firebase.database().ref('uploads/' + this.currentUser + '/' + key).once('value')`
      `.then((snap) => snap.val());`
  `}`

### getImages : get list of images from firebase.

`  getImages(key: String): Observable<ImageDetails[]> {`
    `this.currentUser = key;`
    `console.log ('Inside getImages ');`
    `return this.dbService.list('uploads/' + key + '/');        // here while retrieving we can also send userid with uploads`
  `}`

### getIsUserMapped : get userid from from username.

`  getIsUserMapped() {`
    `return this.isUserMapped;`
  `}`

### getLoggedInUserName : get the current logged in user name.

`  setLoggedInUserName(userName: string) {`
    `this.loggedInUserName = userName;`
    `console.log(this.loggedInUserName);`
  `}`

### getSearchUserName : get the user name searched

`  setSearchUserName(userName: string) {`
    `this.searchUserName = userName;`
    `console.log(this.searchUserName);`
  `}`

### getUserId : get the user id from user name

`getUserId(): String {`
    `return this.userId;`
  `}`

### getUsers : get a list of all user name from firebase

`  getUsers(): Observable<UserList[]> {`
    `return this.dbService.list('userList/');`
  `}`


### setLoggedInUserName : set user name

`  setLoggedInUserName(userName: string) {`
    `this.loggedInUserName = userName;`
    `console.log(this.loggedInUserName);`
  `}`



## UploadService

Upload Service provides all write operations to database . This involve uploading an image, writing a comment , deleting an image , liking an image.


