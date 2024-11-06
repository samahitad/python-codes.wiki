import cmath
def find_roots(a,b,c):
  discriminant = b**2 - 4*a*c
  root1= (-b + cmath.sqrt(discriminant))/(2*a)
  root2 = (-b - cmath.sqrt(discriminant))/(2*a)
  return root1,root2
a= float(input("enter the coefficiant a:"))
b= float(input("enter the coefficient b:"))
c = float(input("enter the coefficient c:"))
if a ==0:
   print("this is not a quadratic equation(a should not be 0)")
else:
    root1, root2 = find_roots(a,b,c)
    print(f"the roots are {root1} and {root2}")
