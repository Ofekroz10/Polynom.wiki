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

**function func1:** Represents the left function of this Complex Function (func1).  
**function func2:** Represents the right function of this Complex Function (func2).  
**Operation op:** Represents the operation between func1 and func2. (can be Plus Times Divide Max Min Comp None Error).  
**private String opString** Represents the operation as string input, can be plus,mult,div,max,min,comp,none  
Constructors and methods implemented:
**public ComplexFunction():** Default constructor, Initialize func1 as empty Polynom, f2 null, and op is None.    
**public ComplexFunction(function func1):** Initialize only func1 and op is None.  
**public ComplexFunction(Operation op, function func1,function f2):** Initialize this Complex Function with given parameters.    
**public ComplexFunction(String action, function func1, function f2):** Initialize the functions and op is initialized by string. (Such as "mult","plus","div","max","min","comp").  
**public double f(double x)**: Computes the y value in x given.  
**public function initFromString(String s):** Returns function type object from a given string. correct string: action(func1,func2), action = {"mult","plus","div","max","min","comp"}, func1, func2 are functions like "2x^2","plus(2x,x)"...  
**public function copy()**: Return function with a deep copy of this Complex Function.  
**public void plus(function func1):** Add to this ComplexFunction the func1 ComplexFunction.  
**public void mult(function func1):** Multiply this ComplexFunction with func1 ComplexFunction.  
**public void div(function func1):** Divide this ComplexFunction with func1 ComplexFunction.  
**public void max(function func1):** Compute the Maximum between this ComplexFunction and func1 ComplexFunction.  
**public void min(function func1):** Compute the Minimum between this ComplexFunction and func1 ComplexFunction.  
**public void comp(function func1):** Wraps the func1 ComplexFunction with this ComplexFunction: this.f(func1(x)).  
**public boolean equals(Object obj):** Returns true if and only if this ComplexFunction is logically equals to obj in the range [-10000,10000]    
**public String toString():** Print the function as: "op(func1,func2)".  
Static functions, Getters and Setters:  
**public function left():** Returns the left function. (func1).
**public function right():** Returns the right function. (func2).
**public Operation getOp():** Returns the operation.   
**private int end2brackes(String s)** return the index that end the first'(' for example "plus(2x,x)" return 9.  
**private double foo(double x)** return f(x) with only 9 numbers after the point.  

Functions_GUI
*** 
Functions_GUI class implements functions interface.

Object and static variables:

**LinkedList<function> collection:** Represents a Linked List of functions to be draw.
**GuiParams guiParams:** represents the gui parameters of the window(width,resolution...)  

Constructors and methods implemented:
**public Functions_GUI()**: Initialize an object with empty Linked List of functions, initialize guiParams to (1000,600,400,new Range(-10,10),new Range(-15,15))  
**public Functions_GUI(Collection<? extends function> c):** Initialize an object with functions given from a collection.
Collection interface methods.  
public void initFromFile(String file): Initialize function to this object from a given file. (Throws IOExepction)  
public void saveToFile(String file): Save the object's functions on a file. (Create new file named "file.txt" if isnt exist. Throws IOExpection).  
public void drawFunctions(int width, int height, Range rx, Range ry, int resolution): Draw the object's function on a graphic window by given parameters.  
public void drawFunctions(String json_file): Draw the object's function on a graphic window by given parameters on json file.  
**private void drawXY(XYChart chart)**: draw x and y axis by xChart lib.
**private String collectionAsStr()** return the collection as string.
**public boolean fromJson(String filename) throws JsonIOException, IOException**: read from json file which his name is filename, and initialize guiParams with the data from the json file.
**private int getLen(double jump)** calculate the length of the array that represent the x and y coordination dependence on jump value.  
**public double getResolutionForArray(Range range_x,int res)** return the resolution by calculate the range length/resolution.  
**public GuiParams getGUIParams()**

GuiParams
***
Object and static variables:  
*private int width,hight,resolution*  represent the window params
*private Range range_x* represents the range x for drawing the window.
*private Range range_y* represents the range y for drawing the window.

Constructors and methods implemented:
**public GuiParams(int width,int hight,int resolution,Range x,Range y)** Initialize this GuiParams with given parameters.  

Other functions:
**public String toString()
getters and setters of the varibles...
**public GuiParams copy()** return new GuiParams, that contains the sames values of parameters.
**public boolean equals(Object o)** return true if the values of the parameters are the same to o parameters.  

GuiParamsArray
***
Use for insert json parameters to an object.  
Contains:
private int Width,Height,Resolution  
private double[] Range_X  
private double[] Range_Y  

**public GuiParams toGuiParams()** return GuiParams object the exist data of the object.

	