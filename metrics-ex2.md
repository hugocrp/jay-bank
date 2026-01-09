# Exercice 2

BankAccount : WMC = 20  CC = 21,7000

## withdrawMoney method with non-trivial logic

Cyclomatic Complexity = 5

### Extract validation logic into a another method
The four validation conditions should be extracted into a helper method named isWithdrawalValid(double withdrawAmount).

The benefits of this refactoring are reduces complexity of withdrawMoney from 5 to 2 i think, improves readability by separating validation logic from business logic and makes the method easier to maintain.

