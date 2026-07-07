<------------  For finding the cordinates lies in X or Y or orgin Co-ordinates ------------------------->
def pointlies():
    a = int(input("Enter x coordinate: "))
    b = int(input("Enter y coordinate: "))

  if a == 0 and b == 0:
      print(f"The point ({a}, {b}) is at the Origin")
  elif a == 0 and (b > 0 or b < 0):
      print(f"The point ({a}, {b}) lies on the Y-axis")
   
  elif b == 0 and (a < 0 or a > 0):
      print(f"The point ({a}, {b}) lies on the X-axis")    
  else:
      print("I don't know, try again.")


pointlies()

## Then it upgraded to this

def pointlies():
    a = int(input("Enter x coordinate: "))
    b = int(input("Enter y coordinate: "))

  if a == 0 and b == 0:
        print(f"The point ({a}, {b}) is at the Origin")
  elif a == 0 and b !=0:
        print(f"The point ({a}, {b}) lies on the Y-axis")
   
  elif b == 0 and a !=0:
        print(f"The point ({a}, {b}) lies on the X-axis")    
  else:
        print("I don't know, try again.")


pointlies()
