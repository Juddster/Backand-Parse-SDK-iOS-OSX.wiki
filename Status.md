# State of the Project

This page lists the areas I believe to be ready (i.e. working with Backand.com's backend), those that I know are not working yet and misc known issues.
Bear in mind that I have not tried everything so, please let me know if you find features/issues that are not listed here and I will add them. Also, let me know how important those features are for you so I can prioritize.

**Working**
* PFObeject
* PFUser
* PFQuery
* PFGeoPoint
* PFCloud (see the [PFCloud page][PFCloud Docs] for instructions)

Also, everything that is not dependent on the REST API (e.g. offline storage) is expected to just work.

**Not Yet Working**
* Array fields (e.g. `somePfObject[@"someArrayField"] = @[obj1, obj2, ob3]`)
* Automatic/Anonymous Users
* Social Login (Facebook/Twitter)
* PFFile
* PFRelation (partially working, but some scenarios don't so, overall, not ready)
* PFAcl / PFRole
* PFSession
* Getting an object count 
* SelectKeys
* Limit/Skip

**Known issues**
* Since automatic user is not yet available, and the client must have a valid session token, you need to use PFUser to either signup or login.

* After signup, `[PFUser currentUser]` doesn't hold a valid user object. For now, you'll also need to `[PFUser login]` after as successful signup.

* PFUser expects the users table to be named "users". This is the default in Backand apps and this is also what they name the users table when migrating data from Parse. Using a different name will prevent PFUser from working with that table. You could still access any table by going through PFObject.

[PFCloud Docs]: https://github.com/Juddster/Backand-Parse-SDK-iOS-OSX/wiki/PFCloud
