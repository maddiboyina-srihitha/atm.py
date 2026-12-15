# atm.py
🏧 ATM Simulator (Python)

A simple command-line ATM simulator written in pure Python. Users can set a PIN, deposit money, withdraw money and check their balance, with PIN verification for every transaction.

✨ Features
Set a PIN with confirmation (enter it twice to verify)
Deposit money after PIN verification
Withdraw money with an insufficient balance check
Check balance after PIN verification
Menu-driven interface that loops until the user chooses to exit
🧠 Concepts Demonstrated
Concept	Where it is used
Functions	set_pin(), deposit(), withdrwal(), check_bal(), services()
Global variables	bal and og_pin shared across functions via global
Loops	while True for the main menu and the PIN setup
Conditional logic	PIN matching, balance checks, menu choices
User input and type conversion	input() with int() and float()
String formatting	f-strings and .center() for the menu header
🚀 Getting Started
Prerequisites
Python 3.6 or higher
No external libraries required
Run the program
bash
python atm.py
📋 Menu Options
--------------------------------------------------
                  Welcome to ATM
--------------------------------------------------
1. Deposit
2. withdrwal
3. Check Balance
4. Set pin
5. Exit

After each transaction, the program asks enter your choice(y/n). Enter y to return to the menu, or anything else to exit.

🧪 Sample Usage
Choose 4 to set your PIN. Enter it, then confirm it.
Choose 1 to deposit. Enter your PIN, then the amount.
Choose 2 to withdraw. Enter your PIN, then the amount.
Choose 3 to check your balance.
Choose 5 to exit.

⚠️ Set your PIN first. Until a PIN is set, deposits and balance checks are rejected.

📐 How It Works
Rule	Behaviour
Initial balance	0
PIN	Stored in memory in the global variable og_pin
Deposit / withdraw / check balance	Require the correct PIN
Withdrawal	Allowed only if the amount is less than or equal to the balance
⚠️ Known Limitations
Data is stored in memory only. The PIN and balance reset when the program exits.
Choosing "Set pin" when a PIN already exists causes an infinite loop. The while True loop in set_pin() has no exit on that path.
A wrong PIN on withdrawal shows no message. deposit() and check_bal() do report it.
Non-numeric input crashes the program with a ValueError, because there is no exception handling.
The PIN is stored as an integer, so leading zeros (such as 0123) are lost, and the 4-digit length is not enforced.
Negative or zero amounts are accepted for deposits and withdrawals.
The PIN is visible while typing, because input() is used instead of getpass.
No transaction history.
🔮 Future Improvements
Add try/except blocks for invalid input
Enforce a 4-digit PIN and use getpass to hide it
Limit PIN attempts (lock after 3 wrong tries)
Validate that amounts are positive
Add a "Change PIN" option
Add transaction history and mini statements
Refactor into a class (ATM) instead of global variables
Save data to a file or database
Fix the withdrwal spelling to withdrawal
📁 Project Structure
atm-simulator/
├── atm.py
└── README.md
👩‍💻 Author

Srihitha Maddiboyina 

📄 License

This project is open source and available for learning purposes.
