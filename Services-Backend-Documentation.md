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

## UploadService

Upload Service provides all write operations to database . This involve uploading an image, writing a comment , deleting an image , liking an image.

Methods in this service 

