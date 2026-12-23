
def menu():
    print("---Bank System---")
    print("1.To Check Balance")
    print("2.To Deposite Amount")
    print("3.To withdraw Amount")
    print("4.To Quit")

balance = 1000
while True:
    menu()
    

    choice = int(input("Enter the choice: "))

    if choice == 4:
        print("Quiting..")
        break

    

    elif choice == 1:
        print("Current balance: ",balance)
    elif choice in {2,3}:
        amt = int(input("Enter the Amount: "))
        if choice == 2:
            
            balance += amt
            print("Account balance: ",balance)

        elif choice == 3:
            
            if amt <= 0:
                print("Withdraw cannot be done.") 
                break
            elif amt > balance:
                print("Insufficient funds")
                break
            else:
                balance -= amt
                print("balance after withdraw: ",balance)

        
        else:
            print("Invalid Choice")
