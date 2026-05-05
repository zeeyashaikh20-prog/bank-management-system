import datetime

class BankSystem:
    def calculate_age(self, dob_string):
        # Format: YYYY-MM-DD
        birth_date = datetime.datetime.strptime(dob_string, "%Y-%m-%d")
        today = datetime.date.today()
        age = today.year - birth_date.year - ((today.month, today.day) < (birth_date.month, birth_date.day))
        return age

    def verify_identity(self, name, aadhaar_name, pan_name):
        # Basic verification: Do all names match?
        return name.lower() == aadhaar_name.lower() == pan_name.lower()

    def create_account(self, name, dob, aadhaar, pan, pin):
        age = self.calculate_age(dob)
        account_type = "Minor" if age < 18 else "Standard"
        
        # In a real app, you'd save this to a database here
        return f"Account created as {account_type}. Welcome {name}!"
