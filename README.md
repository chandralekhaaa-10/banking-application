# Banking Application

A menu-driven banking program written as a Bash script.

## How to run
bash write

## Implementation
The program first asks for the initial balance, then shows a menu in a loop
until the user selects Quit. A case statement handles the four options and
rejects invalid choices. Zero, negative and non-numeric amounts are refused,
and withdrawals cannot exceed the balance. Since Bash only does integer
arithmetic, money is stored in paise and displayed in rupees. Each successful
deposit or withdrawal gets a random transaction ID that is unique within the
run. On quitting, the program shows the number of transactions, total
deposits, total withdrawals and final balance.
