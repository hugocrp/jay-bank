# Exercice 1

| Class                | LOC (approx.) | NOM | Short description of responsibility |
|----------------------|---------------|----|-------------------------------------|
| Bank.class           |        413       | 14 |    Manages a collection of bank accounts, handles account operations , calculates statistics                    |
| BankAccount.class    |       462        | 20 |    Handles account balance and transactions                     |
| Person.class         |      325         | 23 |    Stores and validates account holder data                     |
| BankAccountApp.class |      491         | 2  |    Main application entry point and UI                      |

I don't think the sizes are very accurate for its responsibilities. 
For example, BankAccount is doing a lot of things related to both account management and transaction processing, which could be split into separate classes. Similarly, Person class handles both data storage and validation, which could be separated for better cohesion.