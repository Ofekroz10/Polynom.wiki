<a href="https://imgbb.com/"><img src="https://i.ibb.co/0FtmpKk/Untitled.png" alt="Untitled" border="0"></a>

**Ex1** is made out of 6 classes: Monom , Polynom, ComplexFunction ,Functions_GUI,GuiParams,GuiParamsArray.

**Ex1Test** is made out of 4 classes: ComplexFunctionTest, FunctionGuiTest,MonomTest,PolynomTest.

Monom
***
Monom class implements function interface.
Object variables:   
**double _coefficient** which represents the coefficient of the Monom.    
**int _power** which represents the power of the Monom.  
**int indexNext** which represents the current index of the string got from the constructor.    
Constructors and methods implemented:  
**public Monom(double a, int b)**: Constructor that initialize a as the coefficient and b as the power of the Monom.  
**public Monom(Monom ot):** Copy constructor.  
**public Monom(String s)**: Initialize Monom from a given string.  
**public Monom derivative()**: Returns Monom which represents this Monom's derivative.  
**public double f(double x)**: Computes the y value in x given.  
**public boolean isZero()**: Returns true if and only if the Monom is logically equals to 0.  
**public void add(Monom m)**: Add m to this Monom, only if its power is equal to this Monom's power, the result saved on this Monom.  
**public void subtract(Monom m)**: Subtract m from this Monom, the result saved on this Monom.  
**public void multiply(Monom d)**: Multiply d with this Monom, the result saved on this Monom.  
**public boolean equals(Object obj)**: return true if and only if obj is logically equals to this Monom.  
**public String toString()**: Print the Monom as "ax^b". If the power is 1 it returns "ax". If the power is 0 it returns "a". And if the coefficient is zero it returns "0".  
**public function initFromString(String s)**: Returns function type object from a given string.  
**public function copy()**: Returns a function with a deep copy of this Monom.   
Static functions, Getters and Setters:  
**public static Comparator<Monom> getComp()**: Returns the comparator between Monom's.  
public double get_coefficient().  
**private void set_coefficient(double a)**.  
**private void set_power(int p)**.  
**private static Monom getNewZeroMonom()**: Returns a zero Monom.  
**public double get_power()**.  

Polynom
***
Polynom class implements Polynom_able interface.  
Object variables:  
**LinkedList<Monom> monoms**: Polynom represents a Linked List of Monom's.  
Constructors and methods implemented:
**public Polynom()**: Initialize an empty Polynom.  
**public Polynom(String s)**: Initialize a Polynom from a String such as: "x^2", "-2x^2+44".  
**public double f(double x)**: Computes the y value in x given.  
**public void add(Monom m1)**: Add m1 to this Polynom, only if its power is equal to this Monom's power, the result saved on this Polynom, then its add it to the Polynom and sort it by the bigger power.  
**public void subtract(Monom m1)**: Substract m1 from this Polynom, only if its power is equal to this Monom's power, the result saved on this Polynom, then its add it to the Polynom and sort it by the bigger power.  
**public void multiply(Monom m1)**: Multiply m1 with this Polynom, the result will save on this Polynom.  
**public void multiply(Polynom_able p1)**: Multiply p1 with this Polynom, the result will save on this Polynom.  
**public boolean equals(Object obj)**: Returns true if and only if obj is logically equal to this Polynom.  
Equals between this Polynom and Monom is also valid.  
**public boolean isZero()**: Returns true if and only if this Polynom is logically equal to 0.  
**public double root(double x0, double x1, double eps)**: Returns x which its value is 0 (f(x)=0), between x0 and x1 with approximately of eps.  
**public Polynom_able copy()**: Returns deep copy of this Polynom.  
**public Polynom_able derivative()**: Returns new Polynom_able contains this Polynom derivative.  
**public double area(double x0, double x1, double eps)**: Computes Reimann's Integral between x0 and x1 with eps steps.  
**public Iterator<Monom> iteretor()**: Returns Monom iterator.  
**public String toString()**: Prints the Polynom as "a1x^b1+a2x^b2..anx^bn".  
**public function initFromString(String s)**: Returns function type object from a given string.  
**private Polynom createPolynomFromList(LinkedList<Monom>lst):** return Polynom that contains 'lst' monons.  
**private LinkedList<String> splitBy2chars(String s)** get string like "3x^2+6-78x.." and return linkedlist of monoms by spliting with '+' or '-'
**private LinkedList<String> getMonoms(String s)**

ComplexFunction
***
ComplexFunction class implements complex_function interface.
Object variables:  

function f1: Represents the left function of this Complex Function (f1).
function f2: Represents the right function of this Complex Function (f2).
Operation op: Represents the operation between f1 and f2. (can be Plus/Times/Divide/Max/Min/Comp/None/Error).
Constructors and methods implemented:
public ComplexFunction(): Default constructor, Initialize f1 as empty Polynom, f2 null, and op is None.
public ComplexFunction(function f1): Initialize only f1 and op is None.
public ComplexFunction(Operation op, function f1,function f2): Initialize this Complex Function with given parameters.
public ComplexFunction(String op_str, function f1, function f2): Initialize the functions and op is initialized by string. (Such as "mul","plus","div","max","min","comp").
public double f(double x): Computes the y value in x given.
public function initFromString(String s): Returns function type object from a given string. (Explanation on how it works written in notes in the code itsself).
public function copy(): Return function with a deep copy of this Complex Function.
public void plus(function f1): Add to this ComplexFunction the f1 ComplexFunction.
public void mul(function f1): Multiply this ComplexFunction with f1 ComplexFunction.
public void div(function f1): Divide this ComplexFunction with f1 ComplexFunction.
public void max(function f1): Compute the Maximum between this ComplexFunction and f1 ComplexFunction.
public void min(function f1): Compute the Minimum between this ComplexFunction and f1 ComplexFunction.
public void comp(function f1): Wraps the f1 ComplexFunction with this ComplexFunction: this.f(f1(x)).
public boolean equals(Object obj): Returns true if and only if this ComplexFunction is logically equals to obj and obj is instance of ComplexFunction. (Cannot compare between ComplexFunction and Polynom/Monom).
public String toString(): Print the function as: "op(f1,f2)".
Static functions, Getters and Setters:
public function left(): Returns the left function. (f1).
public function right(): Returns the right function. (f2).
public Operation getOp(): Returns the operation.
Functions_GUI
Functions_GUI class implements functions interface.

Object and static variables:

LinkedList<function> functions: Represents a Linked List of functions to be draw.
File f.
FileReader in.
FileWriter fw.
BufferedReader b.
Color[] Colors: Contains a list of colors.
Constructors and methods implemented:
public Functions_GUI(): Initialize an object with empty Linked List of functions.
public Functions_GUI(Collection<? extends function> c): Initialize an object with functions given from a collection.
Collection interface methods.
public void initFromFile(String file): Initialize function to this object from a given file. (Throws IOExepction)
public void saveToFile(String file): Save the object's functions on a file. (Create new file named "file" if isnt exist. Throws IOExpection).
public void drawFunctions(int width, int height, Range rx, Range ry, int resolution): Draw the object's function on a graphic window by given parameters.
public void drawFunctions(String json_file): Draw the object's function on a graphic window by given parameters on json file.