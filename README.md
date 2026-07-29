#include <stdio.h>

int main() {
    // Initializing bank details
    char account_holder[50] = "Monica";
    long account_number = 9876543210;
    double balance = 10000.00; // Starting balance
    int choice;
    double amount;

    // PIN Authentication Setup
    int correct_pin = 1234; 
    int entered_pin;
    int attempts = 0;
    int max_attempts = 3;
    int access_granted = 0;

    // The Security Screen
    printf("=========================================\n");
    printf("           BANK SECURITY LOGIN           \n");
    printf("=========================================\n");

    while (attempts < max_attempts) {
        printf("Enter your 4-digit PIN: ");
        scanf("%d", &entered_pin);

        if (entered_pin == correct_pin) {
            access_granted = 1;
            printf("\nSUCCESS: Access Granted. Welcome back, %s!\n", account_holder);
            break; 
        } else {
            attempts++;
            printf("ERROR: Incorrect PIN. You have %d attempts left.\n\n", max_attempts - attempts);
        }
    }

    // If they failed 3 times, lock the program and exit
    if (access_granted == 0) {
        printf("CRITICAL ERROR: Maximum attempts reached. Account locked.\n");
        return 1; // The '1' tells the computer the program closed due to an error
    }

    // Main Bank Menu (Only runs if access_granted == 1)
    do {
        printf("\n=========================================\n");
        printf("       INDIAN BANK SIMULATOR (INR)       \n");
        printf("=========================================\n");
        printf("1. View Account Details\n");
        printf("2. Deposit Money\n");
        printf("3. Withdraw Money\n");
        printf("4. Check Balance\n");
        printf("5. Exit\n");
        printf("-----------------------------------------\n");
        printf("Enter your choice (1-5): ");
        
        scanf("%d", &choice);

        switch (choice) {
            case 1:
                printf("\n--- ACCOUNT DETAILS ---\n");
                printf("Account Holder : %s\n", account_holder);
                printf("Account Number : %ld\n", account_number);
                printf("Current Balance: Rs. %.2f\n", balance);
                break;

            case 2:
                printf("\nEnter amount to deposit (in INR): Rs. ");
                scanf("%lf", &amount);
                
                if (amount > 0) {
                    balance += amount;
                    printf("SUCCESS: Deposited Rs. %.2f\n", amount);
                    printf("Updated Balance: Rs. %.2f\n", balance);
                } else {
                    printf("ERROR: Deposit amount must be greater than 0!\n");
                }
                break;

            case 3:
                printf("\nEnter amount to withdraw (in INR): Rs. ");
                scanf("%lf", &amount);
                
                if (amount <= 0) {
                    printf("ERROR: Invalid amount! Enter a value greater than 0.\n");
                } else if (amount > balance) {
                    printf("ERROR: Insufficient balance! Your balance is Rs. %.2f\n", balance);
                } else {
                    balance -= amount;
                    printf("SUCCESS: Withdrew Rs. %.2f\n", amount);
                    printf("Updated Balance: Rs. %.2f\n", balance);
                }
                break;

            case 4:
                printf("\n--- BALANCE ENQUIRY ---\n");
                printf("Your available balance is: Rs. %.2f\n", balance);
                break;

            case 5:
                printf("\nThank you for using Indian Bank Simulator. Have a great day!\n");
                break;

            default:
                printf("\nERROR: Invalid selection! Please enter a number between 1 and 5.\n");
        }
    } while (choice != 5);

    return 0;
}# Bank-Account-Management-Simulator
A secure command-line bank simulator in C featuring PIN authentication.
