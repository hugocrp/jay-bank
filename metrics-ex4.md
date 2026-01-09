# Exercice 4

## BankAccount.java : 
 ### Issue #1:
Null pointers should not be dereferenced BankAccount.java:167 :
A reference that is null must never be accessed. If you try to call a method or use a field on a null value, Java will throw a NullPointerException and the program can crash. This can also leak debugging details or let attackers see internal information.

### Issue #2:
Private fields only used as local variables in methods should become local variables BankAccount.java:22 :
If a private field is only used within a single method, it should be converted to a local variable within that method. This improves code readability and maintainability by reducing the scope of the variable and making it clear that it is not intended to be used outside of that method.

### Issue #3:
Static fields should not be updated in constructors BankAccount.java:31 :
Static fields belong to the class itself rather than to any specific instance. Updating static fields in constructors can lead to unexpected behavior, especially when multiple instances of the class are created.

### Overall Impact on WMC and CBO:

In general, SonarLint issues like these can increase WMC and CBO metrics, which are often correlated with a higher possibility of code quality issues. Addressing these issues can help improve the overall maintainability and reliability of the code.