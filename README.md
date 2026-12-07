# Interactive-Calculator-Unit-Converter.
"""
Interactive Calculator & Unit Converter
A beginner-friendly CLI program.

Concepts practiced: functions, conditionals, dictionaries,
while-loop input validation, and try/except.
"""

# ---------------------------------------------------------------
# Currency rates are FIXED example values (1 USD = ... of each).
# Real rates change daily, so update these or fetch them from an API.
# ---------------------------------------------------------------
RATES_PER_USD = {
    "USD": 1.0,
    "EUR": 0.92,
    "GBP": 0.79,
    "INR": 83.0,
    "JPY": 150.0,
}


# ---------------------------------------------------------------
# Input helpers (all validation lives here, using while loops)
# ---------------------------------------------------------------
def get_number(prompt):
    """Keep asking until the user types a valid number."""
    while True:
        text = input(prompt).strip()
        try:
            return float(text)
        except ValueError:
            print("  Invalid input. Please enter a number (e.g. 12 or 3.5).")


def get_menu_choice(prompt, valid_choices):
    """Keep asking until the user picks one of the valid choices."""
    while True:
        choice = input(prompt).strip().lower()
        if choice in valid_choices:
            return choice
        print(f"  Invalid choice. Please pick one of: {', '.join(valid_choices)}")


def get_currency(prompt):
    """Keep asking until the user enters a supported currency code."""
    while True:
        code = input(prompt).strip().upper()
        if code in RATES_PER_USD:
            return code
        print(f"  Unsupported currency. Choose from: {', '.join(RATES_PER_USD)}")


# ---------------------------------------------------------------
# Calculation functions
# ---------------------------------------------------------------
def calculate(a, op, b):
    """Return the result of a op b, or None if it can't be done."""
    if op == "+":
        return a + b
    elif op == "-":
        return a - b
    elif op == "*":
        return a * b
    elif op == "/":
        if b == 0:
            return None  # division by zero
        return a / b


def km_to_miles(km):
    return km * 0.621371


def miles_to_km(miles):
    return miles / 0.621371


def celsius_to_fahrenheit(c):
    return c * 9 / 5 + 32


def fahrenheit_to_celsius(f):
    return (f - 32) * 5 / 9


def convert_currency(amount, from_code, to_code):
    """Convert via USD: first to USD, then to the target currency."""
    in_usd = amount / RATES_PER_USD[from_code]
    return in_usd * RATES_PER_USD[to_code]


# ---------------------------------------------------------------
# Menu handlers
# ---------------------------------------------------------------
def run_calculator():
    print("\n--- Calculator ---")
    a = get_number("First number: ")
    op = get_menu_choice("Operation (+, -, *, /): ", ["+", "-", "*", "/"])
    b = get_number("Second number: ")

    result = calculate(a, op, b)
    if result is None:
        print("Error: you can't divide by zero.")
    else:
        print(f"Result: {a} {op} {b} = {result:.4g}")


def run_unit_converter():
    print("\n--- Unit Converter ---")
    print("1) Kilometres -> Miles")
    print("2) Miles -> Kilometres")
    print("3) Celsius -> Fahrenheit")
    print("4) Fahrenheit -> Celsius")
    choice = get_menu_choice("Choose (1-4): ", ["1", "2", "3", "4"])

    if choice == "1":
        km = get_number("Kilometres: ")
        print(f"{km} km = {km_to_miles(km):.2f} miles")
    elif choice == "2":
        miles = get_number("Miles: ")
        print(f"{miles} miles = {miles_to_km(miles):.2f} km")
    elif choice == "3":
        c = get_number("Celsius: ")
        print(f"{c} °C = {celsius_to_fahrenheit(c):.2f} °F")
    else:
        f = get_number("Fahrenheit: ")
        print(f"{f} °F = {fahrenheit_to_celsius(f):.2f} °C")


def run_currency_converter():
    print("\n--- Currency Converter ---")
    print("Supported:", ", ".join(RATES_PER_USD))
    print("(Rates are fixed examples, not live.)")

    # Loop until the amount is a non-negative number
    while True:
        amount = get_number("Amount: ")
        if amount >= 0:
            break
        print("  Amount can't be negative.")

    from_code = get_currency("From currency: ")
    to_code = get_currency("To currency: ")
    result = convert_currency(amount, from_code, to_code)
    print(f"{amount:.2f} {from_code} = {result:.2f} {to_code}")


# ---------------------------------------------------------------
# Main program loop
# ---------------------------------------------------------------
def main():
    print("=== Calculator & Unit Converter ===")

    while True:
        print("\nMain Menu")
        print("1) Calculator")
        print("2) Unit converter")
        print("3) Currency converter")
        print("4) Quit")
        choice = get_menu_choice("Choose (1-4): ", ["1", "2", "3", "4"])

        if choice == "1":
            run_calculator()
        elif choice == "2":
            run_unit_converter()
        elif choice == "3":
            run_currency_converter()
        else:
            print("Goodbye!")
            break


if __name__ == "__main__":
    main()
