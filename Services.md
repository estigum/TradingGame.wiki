## These will be things that manage certain parts of the system
### UserManagement
* Description: This will be responsible for managing all users in the system.  You will go to this to setup a new user, verify a user.  Get a userId for a given user.
* Data
* * UserList - This will keep all users
* Methods
* * Add()
* * * Parameters:
* * * * UserName
* * * * FullName
* * * * Password
* * * * Comment
* * * * CreatedBy
* * * Return Value: (If it can't add user it will throw an exception. If it can't add user it will throw exception)
* * * * User
* * Get()
* * * Parameters:
* * * * UserName
* * * Return Value: (If it can't find user it will return None)
* * * * User
* * Modify()
* * * Parameters:
* * * * User
* * * * LastUpdatedBy
* * * Return Value: (If it can't find user it will throw an exception.  If it can't update user it will throw exception)
* * * * User
* * Delete()
* * * Parameters:
* * * * UserName
* * * * LastUpdatedBy
* * * Return Value: (If it can't find user it will throw an exception. If it can't delete user it will throw exception)
* * * * True/False
### AccountManagement
* Description: This will manage all accounts for all users.  All their currency accounts.