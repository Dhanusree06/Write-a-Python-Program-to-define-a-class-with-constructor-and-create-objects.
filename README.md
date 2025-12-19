# Write-a-Python-Program-to-define-a-class-with-constructor-and-create-objects.
ovpay=0
sum=0
for i in range(1,11):
    print("enter working hours of emp",i,":")
    h=int(input())
    if(h>40):
        extra=h-40
        ovpay=extra*12
        print("over time pay of emp",i,"is",ovpay)
        sum=sum+ovpay
    else:
        print("no overtime pay")
    print("total overtime pay of all employees:",sum)
Output
Enter the coordinates of a first point P1(x1,y1,z1): 1 2 3
1 2 3
Enter the coordinates of a second point P2(x2,y2,z2): 2 3 4
2 3 4
Distance from origin to P1: 3.7416573867739413
Distance from origin to P2: 5.385164807134504
Distance from P1 to P2: 1.7320508075688772
