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
* * Status
* * CreatedAt
* * CreatedBy
* * LastUpdatedAt
* * LastUpdatedBy
### Account
* Description: This keeps track of a single currency for a given user 
* Fields
* * AccountId
* * UserId
* * Currency
* * Amount
* * Status
* * CreatedAt
* * CreatedBy
* * LastUpdatedAt
* * LastUpdatedBy
### AccountTransaction
* Description: This is a deposit issued for a user for a given currency
* Fields
* * TransId
* * AccountId
* * TranType (Deposit, Withdrawal, MarginCall)
* * Status (Pending, Complete, Cancelled)
* * Amount
* * CreatedAt
* * CreatedBy
* * LastUpdatedAt
* * LastUpdatedBy
### Loan
* Description : This keeps loan information for a given user and currency
* Fields
* * LoanId
* * UserId
* * Currency
* * Status
* * Amount
* * Interest
* * CreatedAt
* * CreatedBy
* * LastUpdatedAt
* * LastUpdatedBy
### LoanTransaction
* Description: This will is interest, payment
* Fields
* * LoanId
* * Amount
* * Type
* * CreatedAt
* * CreatedBy 
