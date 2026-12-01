
def calculator():
    print("\n--- Basic Calculator ---")

    while True:
        try:
            num1 = float(input("Enter first number: "))
            break
        except ValueError:
            print("Invalid input! Enter a number.")

    while True:
        try:
            num2 = float(input("Enter second number: "))
            break
        except ValueError:
            print("Invalid input! Enter a number.")

    print("1. Addition (+)")
    print("2. Subtraction (-)")
    print("3. Multiplication (*)")
    print("4. Division (/)")

    choice = input("Choose an operation: ")

    if choice == "1":
        print("Result:", num1 + num2)
    elif choice == "2":
        print("Result:", num1 - num2)
    elif choice == "3":
        print("Result:", num1 * num2)
    elif choice == "4":
        if num2 != 0:
            print("Result:", num1 / num2)
        else:
            print("Error! Division by zero is not allowed.")
    else:
        print("Invalid operation!")


def unit_converter():
    print("\n--- Unit Converter ---")
    print("1. Kilometres to Miles")
    print("2. Celsius to Fahrenheit")

    choice = input("Choose conversion: ")

    while True:
        try:
            value = float(input("Enter value: "))
            break
        except ValueError:
            print("Invalid input! Enter a number.")

    if choice == "1":
        miles = value * 0.621371
        print("Miles:", round(miles, 2))
    elif choice == "2":
        fahrenheit = (value * 9/5) + 32
        print("Fahrenheit:", round(fahrenheit, 2))
    else:
        print("Invalid choice!")


def currency_converter():
    print("\n--- Currency Converter ---")
    print("INR to USD")

    while True:
        try:
            inr = float(input("Enter amount in INR: "))
            if inr < 0:
                print("Amount cannot be negative!")
                continue
            break
        except ValueError:
            print("Please enter a valid amount.")

    exchange_rate = 0.012  # Example rate; update when needed
    usd = inr * exchange_rate

    print("USD:", round(usd, 2))


def main():
    while True:
        print("\n===== MAIN MENU =====")
        print("1. Calculator")
        print("2. Unit Converter")
        print("3. Currency Converter")
        print("4. Exit")

        choice = input("Enter your choice: ")

        if choice == "1":
            calculator()
        elif choice == "2":
            unit_converter()
        elif choice == "3":
            currency_converter()
        elif choice == "4":
            print("Thank you for using the program!")
            break
        else:
            print("Invalid choice! Please try again.")


main()
