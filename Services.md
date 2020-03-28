## These will be things that manage certain parts of the system
### UserManagement
* Description: This will be responsible for managing all users in the system.  You will go to this to setup a new user, verify a user.  Get a userId for a given user.
* Data
* * UserList - This will keep all users
* Methods
* * AddUser()
* * * Parameters:
* * * * UserName
* * * * FullName
* * * * Password
* * * * Comment
* * * Return Value: (If it can't add user it will throw an exception)
* * * * User
* * GetUser()
* * * Parameters:
* * * * UserName
* * * Return Value: (If it can't find user it will return None)
* * * * User