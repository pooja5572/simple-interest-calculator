
# Simple Interest Calculator

## 1. Aim
To understand and calculate Simple Interest using Principal, Rate and Time.

## 2. Introduction
Simple Interest is calculated only on the principal amount.
It is same every year and is used in banks, loans and FD.

## 3. Formula
SI = (P x R x T) / 100
Total Amount = P + SI

P = Principal Amount
R = Rate of Interest per year (%)
T = Time in Years

## 4. Instructions to Run
1. Clone the repository.
2. Run simple-interest.sh file.
3. Enter the principal amount.
4. Enter the rate of interest.
5. Enter the number of years.
6. Result will be displayed.

## 5. Example 1
P = 10000, R = 5%, T = 2 years
SI = (10000 x 5 x 2) / 100 = 1000
Total Amount = 10000 + 1000 = 11000

## 6. Example 2
P = 50000, R = 8%, T = 3 years
SI = (50000 x 8 x 3) / 100 = 12000
Total Amount = 50000 + 12000 = 62000

## 7. Python Code
P = float(input("Enter Principal: "))
R = float(input("Enter Rate: "))
T = float(input("Enter Time: "))
SI = (P * R * T) / 100
Total = P + SI
print("Simple Interest:", SI)
print("Total Amount:", Total)

## 8. Sample Output
Enter Principal: 10000
Enter Rate: 5
Enter Time: 2
Simple Interest: 1000.0
Total Amount: 11000.0

## 9. Conclusion
With this calculator we can easily find Simple Interest and Total Amount for any values.
