import datetime

class BankSystem:
    def __init__(self):
        self.accounts = {}

    def create_account(self):
        print("--- Create Account ---")
        full_name = input("Enter Full Name: ")
        dob_input = input("Enter DOB (YYYY-MM-DD): ")
        adhar = input("Enter Aadhaar Number: ")
        pan = input("Enter PAN Number: ")
        
        # Identity Verification Logic
        # In a real app, you would use an API here. For now, we simulate the check.
        print(f"Verifying {full_name} against Aadhaar and PAN records...")
        
        # Age Calculation
        dob = datetime.datetime.strptime(dob_input, "%Y-%m-%d")
        today = datetime.date.today()
        age = today.year - dob.year - ((today.month, today.day) < (dob.month, dob.day))
        
        account_type = "Minor" if age < 18 else "Standard"
        print(f"Account Category: {account_type}")

        pin = input("Set a 4-digit security PIN: ")
        if len(pin) != 4 or not pin.isdigit():
            print("Invalid PIN. Must be 4 digits.")
            return

        acc_id = len(self.accounts) + 1001
        self.accounts[acc_id] = {
            "name": full_name,
            "dob": dob_input,
            "adhar": adhar,
            "pan": pan,
            "pin": pin,
            "balance": 0.0,
            "type": account_type
        }
        print(f"Account created successfully! Your Account ID is: {acc_id}")

    def access_account(self):
        acc_id = int(input("Enter Account ID: "))
        if acc_id not in self.accounts:
            print("Account not found.")
            return

        pin_attempt = input("Enter 4-digit PIN: ")
        if pin_attempt == self.accounts[acc_id]["pin"]:
            self.account_menu(acc_id)
        else:
            print("Incorrect PIN. Access Denied.")

    def account_menu(self, acc_id):
        acc = self.accounts[acc_id]
        while True:
            print(f"\n--- Welcome {acc['name']} ---")
            print("1. Check Balance\n2. Deposit\n3. Withdraw\n4. Exit")
            choice = input("Select option: ")
            
            if choice == "1":
                print(f"Current Balance: ₹{acc['balance']}")
            elif choice == "2":
                amt = float(input("Enter amount to deposit: "))
                acc['balance'] += amt
                print("Deposit successful.")
            elif choice == "3":
                amt = float(input("Enter amount to withdraw: "))
                if amt <= acc['balance']:
                    acc['balance'] -= amt
                    print("Withdrawal successful.")
                else:
                    print("Insufficient funds.")
            elif choice == "4":
                break

# To run the system
bank = BankSystem()
# bank.create_account()
