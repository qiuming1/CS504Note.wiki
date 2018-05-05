    1. " error" handling in Java.
    2. Allow for a "clean way" to handle "error" or exit program.
        eg: divide by zero.

### Use Try-Catch

    try{
          y = 10/0;
     }catch(Exception e){
         System.out.println("can not divide by 0");
    }

![throwable](https://www.roseindia.net/java/java-exception/exception.gif)

    Exceptions need to be checked by method with try-catch or propergate up to call main method

**Method**

    public void method.name(...) throws Exceptions{}
![try-catch](http://toppertips.com/wp-content/uploads/2018/02/java-try-catch-structure.png)