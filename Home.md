<a href="https://imgbb.com/"><img src="https://i.ibb.co/0FtmpKk/Untitled.png" alt="Untitled" border="0"></a>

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
Monom secondMonom = new Monom("1.999999999999x^2");`
Equals function able to compare monom and polynom, by using polynom's equals function. (Its allow because a.equals(b) = b.equals(a)). Monom class also contains the add and multiply function. for example
`Monom firstMonom = new Monom("-2x");
Monom secondMonom = new Monom("-2x");
firstMonom.mult(secondMonom);` -> firstMonom = 4x^2




boolean eq = firstMonom.equals(secondMonom);` -> eq = ture.
Equals function can compare monom and polynom, 
