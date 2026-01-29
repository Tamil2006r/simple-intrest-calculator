# Simple Interest Calculator

# Formula:
# Simple Interest (SI) = (Principal * Rate * Time) / 100

def calculate_simple_interest(principal, rate, time):
    si = (principal * rate * time) / 100
    return si

# Taking inputs from the user
p = float(input("Enter the Principal amount: "))
r = float(input("Enter the Rate of interest: "))
t = float(input("Enter the Time in years: "))

# Calculate SI
simple_interest = calculate_simple_interest(p, r, t)

# Display result
print(f"Simple Interest = {simple_interest}")
