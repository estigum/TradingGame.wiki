# Entities in the system
## User Entities
### User
* Description : This just is information about the user 
* Fields
* * UserId
* * UserName
* * FullName
* * Password
* * Comment (This is to tell you a little bit about the user)
* * CreatedAt
* * CreatedBy
* * LastUpdatedAt
* * LastUpdatedBy
### Account
* Description: This keeps track of a single currency for a given user 
* Fields
* * UserId
* * Currency
* * Amount
* * CreatedAt
* * CreatedBy
* * LastUpdatedAt
* * LastUpdatedBy
### AccountTransaction
* Description: This is a deposit issued for a user for a given currency
* Fields
* * UserId
* * Currency
* * TranType (Deposit, Withdrawal)
* * Amount
* * CreatedAt
* * CreatedBy
### Loan
* Description : This keeps loan information for a given user and currency
* Fields
* * UserId
* * Currency
* * Amount

### AccountManagement
