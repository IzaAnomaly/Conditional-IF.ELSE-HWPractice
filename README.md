# Conditional-IF.ELSE-HWPractice
Using if-elif-else

"""
# Problem 1
"""
**__Receive one integer. If the integer is a multiple of 5, return True. If not, return
False.**__
"""
"""**__ Expected Output**__ - *Program run twice with two different numbers
please enter a whole number to see if it is divisible by 5: 25
True
please enter a whole number to see if it is divisible by 5: 61
False*
"""
#### Your code below ####

num = input("Please enter a whole number to see if it is divisible by 5: ") #ask
user for input
num1 = int(num) % 5 #converts the variable "num" into an int data type. I use the
modulus operator because IF the number is divisible by 5, then the remainder would
output a 0.
if num1 == 0:
print("True")
else: #this is when the remainder is NOT 0
print("False")


**__#Problem 2
"""
Ask the user to enter two numbers, the first is the dividend and the second
the divisor. Determine if the dividend can divided by the divisor evenly**__

**__Expected ouput**__ - *program ran twice with two different numbers.
please enter a whole number to see if it is divisible by the second number evenly:
25
Please enter the divisor (number to divide by): 5
The number 25 is divisible by 5 evenly.
please enter a whole number to see if it is divisible by the second number evenly:
1025
Please enter the divisor (number to divide by): 6
The number 1025 is not divisible by 6 evenly.*
"""
#### Your code below ####
#user input as a whole number (an int data type)
dividend = int(input("Please enter a whole number to see if it is divisible by the
second number evenly: "))
divisor = int(input("Please enter the divisor (number to divide by): "))
#dividing both numbers to check/verify for the if, else conditions
numCheck = dividend/divisor
if numCheck == divisor: #doing so will check if the second number and divisor are
"even"/same number
print(f"The number {dividend} is divisible by {divisor} evenly.")
else:
print(f"The number {dividend} is not divisible by {divisor} evenly.")


**__#Problem 3
""" Write a program which received four separate grades from a user
calculate the average of the four grades**__
*Depending on the average , let the user know if the grade is one of the following
90 - 100 letter grade A
80 - 89 letter grade B
70 - 79 Letter grade C
60 - 69 Letter grade D
0 - 59 Letter grade F
**__Test your program with a use case to test each of the letter grades.
***** Rememner comments and citations are required to receive full credit
Expected Outpuot:__*
Please enter grade 1: 65
Please enter grade 2: 69
Please enter grade 3: 98
Please enter grade 4: 88
80.0 is a B
"""
#### Your code below ####
#user input, float
grade1 = float(input("Please enter grade 1: "))
grade2 = float(input("Please enter grade 2: "))
grade3 = float(input("Please enter grade 3: "))
grade4 = float(input("Please enter grade 4: "))
#finding the average of all user's grades
gradeAvg = (grade1 + grade2 + grade3 + grade4)/4
#sorting out what letter the grade average is
if gradeAvg >= 90: #A is 90-100
print(f"{gradeAvg} is a A")
elif gradeAvg >= 80: #B is 80-89
print(f"{gradeAvg} is a B")
elif gradeAvg >= 70: #C is 70-79
print(f"{gradeAvg} is a C")
elif gradeAvg >= 60: #D is 60-69
print(f"{gradeAvg} is a D")
else: #F is 0-59
print(f"{gradeAvg} is a F")
