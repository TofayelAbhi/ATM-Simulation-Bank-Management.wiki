  
**Title:** Signup

**Actor:** User, Bank

**Scenario:**

1. User accesses the bank's ATM.
2. User selects the "Signup" option from the main menu.
3. User is prompted to enter their personal details such as name, address, date of birth, etc.
4. User enters their account details including account number and initial deposit amount.
5. ATM validates the entered information.
6. If the information is valid, ATM sends the details to the bank's server for account creation.
7. Bank's server creates the user account and sends a confirmation message to the ATM.
8. ATM confirms successful signup to the user and prompts them to proceed with other transactions.
9. If the information is invalid or incomplete, ATM displays an error message and prompts the user to re-enter the details.

**Exception:**

- Invalid Information: If the user enters incorrect or incomplete details, the ATM will display an error message and prompt the user to correct the information.
- Server Unavailability: If the bank's server is unavailable, the signup process cannot be completed, and the user will be prompted to try again later.

**Precondition:**

- User has a valid ID or bank card.
- User is not already registered with the bank.
- ATM is operational and connected to the bank's server.

**Postcondition:**

- Successful: User's account is successfully created, and they can proceed with other transactions.
- Unsuccessful: User encounters errors during signup process, and they are prompted to try again or contact the bank for assistance.

---

**Title:** Login

**Actor:** User, Bank

**Scenario:**

1. User inserts their bank card into the ATM.
2. User selects the "Login" option from the main menu.
3. User enters their account number and PIN.
4. ATM validates the entered credentials with the bank's server.
5. If the credentials are valid, ATM grants access to the user's account.
6. User can now proceed with various banking transactions.
7. If the credentials are invalid, ATM displays an error message and prompts the user to try again.

**Exception:**

- Invalid Credentials: If the user enters an incorrect account number or PIN, the ATM will deny access and display an error message.
- Server Unavailability: If the bank's server is unavailable, the login process cannot be completed, and the user will be prompted to try again later.

**Precondition:**

- User has a valid bank card.
- User knows their account number and PIN.
- ATM is operational and connected to the bank's server.

**Postcondition:**

- Successful: User successfully logs into their account and can proceed with transactions.
- Unsuccessful: User encounters errors during login process, and they are prompted to try again or contact the bank for assistance.

---

**Title:** Cash Deposit

**Actor:** User

**Scenario:**

1. User inserts their bank card into the ATM.
2. User selects the "Cash Deposit" option from the main menu.
3. User enters the amount of cash they wish to deposit.
4. User places the cash into the designated slot.
5. ATM validates the deposited amount and updates the user's account balance.
6. ATM provides a receipt for the deposited amount if requested.

**Exception:**

- Incorrect Amount: If the user enters an incorrect amount of cash, ATM will display an error message and prompt the user to correct it.
- Cash Jam: If the cash slot of the ATM is jammed or malfunctioning, the deposit process cannot be completed, and the user will be prompted to try another ATM or contact the bank.

**Precondition:**

- User has a valid bank card.
- ATM is operational and connected to the bank's server.

**Postcondition**:

- Successful: User's cash deposit is successfully processed, and their account balance is updated.
- Unsuccessful: User encounters errors during the deposit process, and they are prompted to try again or contact the bank for assistance.

---

**Title:** Cash Withdrawal

**Actor:** User

**Scenario:**

1. User inserts their bank card into the ATM.
2. User selects the "Cash Withdrawal" option from the main menu.
3. User enters the amount of cash they wish to withdraw.
4. ATM validates the withdrawal amount and user's account balance.
5. If the balance is sufficient, ATM dispenses the requested cash.
6. ATM updates the user's account balance accordingly.
7. User receives a receipt for the withdrawal if requested.

**Exception:**

- Insufficient Funds: If the user tries to withdraw more cash than their account balance allows, the ATM will display an error message and prompt the user to enter a lower amount.
- Cash Jam: If the ATM encounters a cash jam or hardware malfunction, the withdrawal process cannot be completed, and the user will be prompted to try another ATM or contact the bank.

**Precondition:**

- User has a valid bank card.
- ATM is operational and connected to the bank's server.

**Postcondition:**

- Successful: User's cash withdrawal is successfully processed, and their account balance is updated.
- Unsuccessful: User encounters errors during the withdrawal process, and they are prompted to try again or contact the bank for assistance.

---

**Title:** Fast Cash

**Actor:** User

**Scenario:**

1. User inserts their bank card into the ATM.
2. User selects the "Fast Cash" option from the main menu.
3. User selects a predefined amount of cash to withdraw from the options provided.
4. ATM validates the withdrawal amount and user's account balance.
5. If the balance is sufficient, ATM dispenses the requested cash.
6. ATM updates the user's account balance accordingly.
7. User receives a receipt for the withdrawal if requested.

**Exception:**

- Insufficient Funds: If the user's account balance is insufficient for the selected fast cash amount, ATM will display an error message and prompt the user to select a lower amount.
- Cash Jam: If the ATM encounters a cash jam or hardware malfunction, the fast cash transaction cannot be completed, and the user will be prompted to try another ATM or contact the bank.

**Precondition:**

- User has a valid bank card.
- ATM is operational and connected to the bank's server.

**Postcondition:**

- Successful: User's fast cash withdrawal is successfully processed, and their account balance is updated.
- Unsuccessful: User encounters errors during the fast cash transaction, and they are prompted to try again or contact the bank for assistance.

---

**Title**: Balance Inquiry

**Actor:** User

**Scenario:**

1. User inserts their bank card into the ATM.
2. User selects the "Balance Inquiry" option from the main menu.
3. ATM retrieves the user's account balance from the bank's server.
4. ATM displays the account balance on the screen.
5. User can choose to print a receipt for the balance inquiry if requested.

**Exception:**

- Server Unavailability: If the bank's server is unavailable, the balance inquiry process cannot be completed, and the user will be prompted to try again later.

**Precondition:**

- User has a valid bank card.
- ATM is operational and connected to the bank's server.

**Postcondition:**

- Successful: User's account balance is successfully displayed on the ATM screen.
- Unsuccessful: User encounters errors during the balance inquiry process, and they are prompted to try again or contact the bank for assistance.

**Title:** Mini Statement

**Actor**: User

**Scenario:**

1. User inserts their bank card into the ATM.
2. User selects the "Mini Statement" option from the main menu.
3. ATM retrieves the user's recent transactions from the bank's server.
4. ATM displays the mini statement showing the recent transactions on the screen.
5. User can choose to print a receipt for the mini statement if requested.

**Exception:**

- Server Unavailability: If the bank's server is unavailable, the mini statement process cannot be completed, and the user will be prompted to try again later.

**Precondition:**

- User has a valid bank card.
- ATM is operational and connected to the bank's server.

**Postcondition:**

- Successful: User's recent transactions are successfully displayed on the ATM screen.
- Unsuccessful: User encounters errors during the mini statement process, and they are prompted to try again or contact the bank for assistance.

---

**Title:** Pin Change

**Actor:** User

**Scenario:**

1. User inserts their bank card into the ATM.
2. User selects the "Pin Change" option from the main menu.
3. User enters their current PIN number.
4. User inputs a new PIN number and confirms it.
5. ATM validates the new PIN and updates it in the bank's database.
6. ATM confirms the PIN change to the user.

**Exception:**

- Invalid PIN: If the user enters an incorrect current PIN, the ATM will display an error message and prompt the user to try again.
- Server Unavailability: If the bank's server is unavailable, the pin change process cannot be completed, and the user will be prompted to try again later.

**Precondition:**

- User has a valid bank card.
- User knows their current PIN number.
- ATM is operational and connected to the bank's server.

**Postcondition:**

- Successful: User's PIN is successfully changed, and they receive confirmation from the ATM.
- Unsuccessful: User encounters errors during the pin change process, and they are prompted to try again or contact the bank for assistance.

---

**Title:** Exit

**Actor:** User

**Scenario:**

1. User selects the "Exit" option from the main menu.
2. ATM terminates the current session and returns the user's bank card.
3. User retrieves their bank card from the ATM.

**Exception:**

- None

**Precondition:**

- User has completed all desired transactions.
- ATM is operational and connected to the bank's server.

**Postcondition:**

- Successful: User safely exits the ATM session with their bank card.
- Unsuccessful: None. This action always successfully terminates the session.