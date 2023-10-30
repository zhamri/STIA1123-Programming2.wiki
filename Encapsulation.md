## A Bank Account Class

```java
public class BankAccount {
    private double balance; // Private to prevent direct access from outside the class

    public BankAccount(double initialBalance) {
        if (initialBalance >= 0) {
            this.balance = initialBalance;
        } else {
            this.balance = 0;
        }
    }

    // Getter for balance
    public double getBalance() {
        return balance;
    }

    // Method to deposit money
    public void deposit(double amount) {
        if (amount > 0) {
            balance += amount;
        }
    }

    // Method to withdraw money
    public boolean withdraw(double amount) {
        if (amount > 0 && amount <= balance) {
            balance -= amount;
            return true;
        }
        return false;
    }
}
```

## A User Class with Password Validation

```java
public class User {
    private String username;
    private String password;

    public User(String username, String password) {
        this.username = username;
        setPassword(password);
    }

    public String getUsername() {
        return username;
    }

    // Only a setter since the password shouldn't be readable
    public void setPassword(String newPassword) {
        if (isValidPassword(newPassword)) {
            this.password = newPassword;
        } else {
            throw new IllegalArgumentException("Invalid password format.");
        }
    }

    // Private method to validate password strength
    private boolean isValidPassword(String password) {
        // Implement password validation logic such as length, special characters, etc.
        return password.matches("^(?=.*[0-9])(?=.*[a-z])(?=.*[A-Z])(?=.*[@#$%^&+=])(?=\\S+$).{8,}$");
    }
}

```