# baking.system
class Customer:
    """Class to represent a bank customer"""
    def __init__(self, name, customer_id, email):
        self.name = name
        self.customer_id = customer_id
        self.email = email
    
    def get_customer_info(self):
        return f"Customer: {self.name} (ID: {self.customer_id})"


class Account:
    """Class to represent a bank account"""
    def __init__(self, account_number, customer, account_type, balance=0):
        self.account_number = account_number
        self.customer = customer
        self.account_type = account_type  # "Savings" or "Checking"
        self.balance = balance
        self.transaction_history = []
    
    def deposit(self, amount):
        """Deposit money into the account"""
        if amount > 0:
            self.balance += amount
            self.transaction_history.append(f"Deposit: +${amount}")
            print(f"✓ Deposit successful! New balance: ${self.balance:.2f}")
            return True
        else:
            print("✗ Deposit amount must be positive!")
            return False
    
    def withdraw(self, amount):
        """Withdraw money from the account"""
        if amount > 0 and amount <= self.balance:
            self.balance -= amount
            self.transaction_history.append(f"Withdrawal: -${amount}")
            print(f"✓ Withdrawal successful! New balance: ${self.balance:.2f}")
            return True
        elif amount > self.balance:
            print("✗ Insufficient funds!")
            return False
        else:
            print("✗ Withdrawal amount must be positive!")
            return False
    
    def check_balance(self):
        """Check the account balance"""
        return self.balance
    
    def get_transaction_history(self):
        """Get all transactions"""
        return self.transaction_history
    
    def display_account_info(self):
        """Display account information"""
        print(f"\n--- Account Information ---")
        print(f"Account Number: {self.account_number}")
        print(f"Account Type: {self.account_type}")
        print(f"Customer: {self.customer.name}")
        print(f"Current Balance: ${self.balance:.2f}")
        print(f"Transactions: {len(self.transaction_history)}")


class Bank:
    """Class to represent a bank"""
    def __init__(self, name):
        self.name = name
        self.accounts = {}
        self.customers = {}
        self.account_counter = 1000
    
    def add_customer(self, name, email):
        """Add a new customer to the bank"""
        customer_id = len(self.customers) + 1
        customer = Customer(name, customer_id, email)
        self.customers[customer_id] = customer
        print(f"✓ Customer '{name}' added successfully! ID: {customer_id}")
        return customer
    
    def create_account(self, customer_id, account_type, initial_balance=0):
        """Create a new account for a customer"""
        if customer_id not in self.customers:
            print("✗ Customer not found!")
            return None
        
        customer = self.customers[customer_id]
        account_number = f"ACC{self.account_counter}"
        self.account_counter += 1
        
        account = Account(account_number, customer, account_type, initial_balance)
        self.accounts[account_number] = account
        print(f"✓ Account created! Account Number: {account_number}")
        return account
    
    def get_account(self, account_number):
        """Retrieve an account by account number"""
        return self.accounts.get(account_number)
    
    def transfer_money(self, from_account, to_account, amount):
        """Transfer money between accounts"""
        if amount > 0 and from_account.balance >= amount:
            from_account.withdraw(amount)
            to_account.deposit(amount)
            print(f"✓ Transfer successful! {amount} transferred from {from_account.account_number} to {to_account.account_number}")
            return True
        else:
            print("✗ Transfer failed! Check amount and balance.")
            return False
    
    def get_bank_info(self):
        """Get bank information"""
        print(f"\n=== {self.name} ===")
        print(f"Total Customers: {len(self.customers)}")
        print(f"Total Accounts: {len(self.accounts)}")


# Example Usage
if __name__ == "__main__":
    # Create a bank
    bank = Bank("Python Bank")
    bank.get_bank_info()
    
    # Add customers
    customer1 = bank.add_customer("Arjun Dhavale", "arjun@email.com")
    customer2 = bank.add_customer("Jane Smith", "jane@email.com")
    
    # Create accounts
    account1 = bank.create_account(customer1.customer_id, "Savings", 1000)
    account2 = bank.create_account(customer2.customer_id, "Checking", 500)
    
    # Perform transactions
    print("\n--- Transactions ---")
    account1.deposit(500)
    account1.withdraw(200)
    account1.check_balance()
    
    # Transfer money
    print("\n--- Transfer ---")
    bank.transfer_money(account1, account2, 300)
    
    # Display account info
    account1.display_account_info()
    account2.display_account_info()
    
    # Transaction history
    print("\n--- Transaction History ---")
    print(f"Account 1 History: {account1.get_transaction_history()}")
    print(f"Account 2 History: {account2.get_transaction_history()}")
    
    # Final bank info
    bank.get_bank_info()
