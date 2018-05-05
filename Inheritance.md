## Inheritance

***

    1. Creating(deriving) a new class or(object)from an existing one.
    2. The new class inherits all or some methods and variables from the base class.(base on visibility modifies)
        => the new class can create new variables or methods
    3. less time/work
    4. reliable
    5. maintains an "is a " relationship
   ![inheritance](http://gsraj.tripod.com/java/jdo/bank_model.gif)
### Syntax:
    class childClass extends parentclass{}
    only ONE extention

***
### Visibility modifier
![visibality](http://www.cems.uwe.ac.uk/~jsa/UMLJavaShortCourse09/CGOutput/Unit8/unit8(0809)/images/pic005.jpg)

***
### Constructor $ inheritance
    1.The constructor of the base class is called when the subclass is instantiated
    2.Constructors access inherited by the derived class
    3.use super to reference the patent class

***
### Method Overriding
    child class can redefine method of parent class
        => int this case-> the child class will take precedence over the parent method.

***
    Java Object: default extends from objects. everything is object data type.
    println->is -> toString()
    call(toString()) method.
    if override toString() method, system.out will change.