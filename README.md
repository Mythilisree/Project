Bank Account Management System Using Encapsulation (Java)
Problem Statement

Design and implement a Bank Account Management System in Java by applying the principles of Encapsulation.

Create a BankAccount class with private data members and provide public getter and setter methods to access and modify the account details securely.

The system should support the following operations:

Create a bank account with:
Account Number
Account Holder Name
Initial Balance
Deposit money into the account.
Withdraw money from the account after validating sufficient balance.
Display the account details.
Validate user inputs to prevent invalid account numbers, empty account holder names, negative balances, invalid deposits, and invalid withdrawals.
Requirements
Create a class named BankAccount.
Keep all data members private.
Use getter and setter methods to implement encapsulation.
Implement the following methods:
deposit(double amount)
withdraw(double amount)
displayAccountDetails()
Prevent:
Negative account balance
Invalid deposit amounts
Withdrawal amounts greater than the available balance
In the main() method:
Create a bank account.
Set the account details.
Deposit money.
Withdraw money.
Display the updated account information.
