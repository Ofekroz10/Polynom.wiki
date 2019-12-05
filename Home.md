<a href="https://imgbb.com/"><img src="https://i.ibb.co/0FtmpKk/Untitled.png" alt="Untitled" border="0"></a>



**Monom**
***


Welcome to Polynom's wiki. This project help you to learn about polynom. You can create function: polynom, monom, and complex function. First, i will explain about monom calss. monoms are the base of polynoms, monom defined in this form:
ax^b , a is real number and b is natural number. You can init monom object by using this constructor: 
`Monom firstMonom = new Monom(3,4);` -> create 3x^4. 
You can also create by string `Monom firstMonom = new Monom("3x")` equals to `Monom firstMonom = new Monom("3x^1");`.
More examples:
`Monom firstMonom = new Monom("-2");` equals to `Monom firstMonom = new Monom("-2x^0");`
equals to `Monom firstMonom = new Monom(2,0);`. **to init a monom using the string constructor, dont use spaces**.

Monom class implements the interface "function" , so you can use the functions: f(x) - return the value of f(x),
initFromString that return monom from string, clone() is deep copy of the monom, and equals. equals function return true if
the subtraction of two monoms less then EPSILON. for example
`Monom firstMonom = new Monom("2x^2");
Monom secondMonom = new Monom("1.999999999999x^2");
boolean eq = firstMonom.equals(secondMonom);` -> eq = ture.
Equals function can compare monom and polynom, 
Equals function able to compare monom and polynom, by using polynom's equals function. (Its allow because a.equals(b) = b.equals(a)). Monom class also contains the add and multiply function. for example
`Monom firstMonom = new Monom("-2x");
Monom secondMonom = new Monom("-2x");
firstMonom.mult(secondMonom);` -> firstMonom = 4x^2





Polynom
***
Polynom class implements by linkedList of monom type. There is a string constructor `Polynom p = new Polynom("2x+3-4x^2+66x-99+10x-45");` -> create the polynom -4.0x^2+78.0x^1-141.0x^0

**To init polynom from string, enter legal monoms, with "+" or "-" between each monom **
polynom implements polynom_able, which means that you can use add, mult, sub,derivative... you can see java doc html to read more about this functions.
an example to use this functions:
```java
Polynom p1 = new Polynom("3x^7+25x^2-22");
Polynom p2 = new Polynom("-10x^7+25x^3+10");
System.out.println("p1= "+p1.toString());
System.out.println("p2= "+p2.toString());
Polynom_able p3 = p1.copy();
p1.substract(p2);
System.out.println("("+p3.toString()+") - ("+p2.toString() +") = " +p1.toString());
System.out.println("Before mult: "+p1);
Polynom_able mult = p1.copy();
p1.multiply(new Monom("3x^2"));
System.out.println("After mult: "+p1.toString());
p1 = new Polynom("2x^5-3x");
System.out.println("Before mult: "+p1);
p1.multiply(new Polynom("-8x^4+2"));
System.out.println("After mult "+p1.toString());
```
you will get this output:
```java
p1= 3.0x^7+25.0x^2-22.0x^0
p2= -10.0x^7+25.0x^3+10.0x^0
(3.0x^7+25.0x^2-22.0x^0) - (-10.0x^7+25.0x^3+10.0x^0) = 13.0x^7-25.0x^3+25.0x^2-32.0x^0
Before mult: 13.0x^7-25.0x^3+25.0x^2-32.0x^0
After mult: 39.0x^9-75.0x^5+75.0x^4-96.0x^2
Before mult: 2.0x^5-3.0x^1
After mult -16.0x^9+28.0x^5-6.0x^1
```
The equals function return true if this polynom subtract other polynom less then Monon.EPSILON. Equals can compare polynom with monom, by this way: 1. create new polynom from the monom, then return equals of the polynoms.
Polynom class also implement count_function interface. this interface contains two functions: area and root.
Both of them get range(x0,x1), and area return the positive area, by using Riman's sum. for example, for this code:
```java
p4 = new Polynom(new String("3x^2+4-2x^3"));
System.out.println("The area between [-10,7] is: "+p4.area(-2,5.4,0.001));
``` 
that represent this area
<a href="https://ibb.co/XtYk0cf"><img src="https://i.ibb.co/2dZYVG0/Untitled.png" alt="Untitled" border="0"></a>
and the sum is 32
The second function is root, return the root (f(x) =0) between the Xrange. The algorithm is Intermediate value theorem.The func throw ArithmeticException if there is no root in this range.
```java
Polynom p4 = new Polynom("3x^2+220x+2");
System.out.println("The root between [-90,-20] is: " +p4.root(-90,-20,Monom.EPSILON));
```
The result is -73.32424129723222



