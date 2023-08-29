## Q1.Write a program to print first 10 natural numbers

a=int(input("Enter a\n"))

def x(a):

for i in range(1,a+9):

print(a+i)

x(a)

## Q2.Write a program to print  Fibonacci series

def fibonacci_series(n):

    a, b = 0, 1

    for i in range(0,14):

        print(a)

        a, b = b, a + b

fibonacci_series(num_terms)

## Q3.Write a program to find a factorial of first 10 odd numbers

def x(a):

 if a==0|a==1:

  return 1

 else:

  return a*x(a-1)

def y( ):

 for i in range(1,20,2):

  print("Odd no:",i)

  fact=x(i)

  print("FACTORIAL:",fact)

y()

## Q4.Write a program to print first 10 odd numbers

def x():

 for i in range(1,20,2):

  print(i)

x()

## Q5.Write a program to print  first 10 even numbers in reverse order

l=[]

def x():

 for i in range(0,20,2):

  print(i)

  l.append(i)

  l.reverse()

  print(l)

x()

## Q6.Write a program to arrange numbers in half ascending and half descending order .

def arrange_half_ascending_descending():

    m = []

    n = []

    for i in range(1, 6):

        m.append(i)

    if m[0] > m[1]:

        m.reverse()
        
    for i in range(6, 11):

        n.append(i)

    if n[0] < n[1]:

        n.reverse()

        print(m)

        print(n)

arrange_half_ascending_descending()

## Q7.Write a program to separate odd numbers and even numbers from a given array

a=[]

b=[]

def x():

 for i in range(1,11):

  if i%2!=0:

   a.append(i)

   print(a)

  else:

    b.append(i)

    print(b)

x()

## Q8.Accept 10 numbers from user and display their averages

a=[]

def x(c):

 sum=0

 for i in range(b):

  bs=int(input())

  a.append(bs)

  sum+=bs

 return sum

b=int(input())

result=x(b)

print("Sum:",result)

## Q9.Write a program to display all the numbers which are divisible by 11 bu not by 2 between 100 and 500

def x():

 for i in range(100,500):

   if i%11==0 and i%2 !=0:

     print("They are divisible by 11 only",i)

   else:

     print("They are divisible by 2 only",i)

x()

## Q10.Write a program that keep on accepting numbers from the user until user enters 00. Display factorial of entered numbers

def factorial(n):

    if n == 0 or n == 1:

        return 1

    else:

        return n * factorial(n - 1)

def main():

    while True:

        num = input("Enter a number (or '00' to exit): ")

        if num == '00':

            break

        num = int(num)

        fact = factorial(num)

        print(f"Factorial of {num} is {fact}")

main()






