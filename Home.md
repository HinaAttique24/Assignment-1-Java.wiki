###  QNo:1 What is Class in Java?

 Ans: If we consider the real-world we can find many objects around us, Cars, Dogs, Humans, etc. All these objects have a state and behavior.If we consider a dog then its state is name , breed , colour and its behavior is barking , runing and hugry . Software also have state and behaviour .A software object's state is stored in fields and behavior is shown via methods. simply an entity that has state and behavior is known as an object e.g. chair, bike, marker, pen, table, car etc.

###  QNo:2 Difference between local & class variable ?

### Ans: Local variables:
Variables defined inside methods, constructors or blocks are called local variables. The variable will be declared and initialized within the method and the variable will be destroyed when the method has completed.

### Class variable : 
Class variables are variables declared with in a class, outside any method, with the static keyword.

### QNo:3 What is constructors in java ?

Ans : When discussing about classes, one of the most important sub topic would be constructors. Every class has a constructor. If we do not explicitly write a constructor for a class the Java compiler builds a default constructor for that class.Each time a new object is created, at least one constructor will be invoked. The main rule of constructors is that they should have the same name as the class. A class can have more than one constructor.

### QNo:4 What is getter & setter in java ?

Ans:
The public set() and get() methods are the access points of the instance variables of any class in java. These methods are referred as getters and setters. Therefore any class that wants to access the variables should access them through these getters and setters.

### QNo: 5 What is Access Modifiers in java ?

Ans:There are foue type of access modifiers.

### 1.  Private modifier :  
 Methods, Variables and Constructors that are declared private can only be accessed within the declared class itself.
Variables that are declared private can be accessed outside the class if public getter methods are present in the class.

### 2. Public modifier : 
A class, method, constructor, interface etc declared public can be accessed from any other class. Therefore fields, methods, blocks declared inside a public class can be accessed from any class belonging to the Java Universe.

### 3.Protected modifiers: 
ariables, methods and constructors which are declared protected in a superclass can be accessed only by the subclasses in other package.

### 4. Default modifiers:
Default access modifier means we do not explicitly declare an access modifier for a class, field, method, etc.
A variable or method declared without any access control modifier is available to any other class in the same package.

### QNo:6 What is non Access modifiers in java?

Ans: Non-access modifiers do not change the accessibility of variables and methods, but they do provide them special properties. Non-access modifiers are of 5 types,

1. Final
2. Static
3. Transient
4. Synchronized
5. Volatile

 