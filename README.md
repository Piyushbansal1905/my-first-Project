email = input("Apna Email btao ")
password = input("Apna password btao ")

if email == "campusx@gmail.com" and password == "11223344":
    print("Welcome")

elif email == "campusx@gmail.com" and password != "11223344":
    password = input("Repeat password ")
    
    if password == "11223344":
        print("Finally correct")
    else:
        print("Still incorrect")

else:
    print("Incorrect credentials")
