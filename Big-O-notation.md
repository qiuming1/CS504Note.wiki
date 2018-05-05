    - measure the complexity of an algorithm
    - O(n): O- is the big O notation (ignore); n - n complacity in rotation on data size(scalability);
![bigO](https://www.packtpub.com/graphics/9781783988181/graphics/8181_02_05.jpg)

![sheet](https://itimetraveler.github.io/gallery/sort-algorithms/big-o.png)

***

### Types complacity
[八大排序算法总结与java实现](https://itimetraveler.github.io/2017/07/18/%E5%85%AB%E5%A4%A7%E6%8E%92%E5%BA%8F%E7%AE%97%E6%B3%95%E6%80%BB%E7%BB%93%E4%B8%8Ejava%E5%AE%9E%E7%8E%B0/)

    1.O(1)- constant complexity: constant time regardless data size
            1 process 1 second
           10 process 1 second
          100 process 1 second
    2.O(log n) - log arithmic complexity
            -binary search
    3. O(n) - linear
    4. O(n log n) - combination of 2 process
         first loop O(n)
        second loop O(log n) - mergesort
    5. O(n^2)- quadratic complexity : double for loop
    6. O(2^n) - exponential

***

### Linear search O(n)
![linear](https://www.tutorialspoint.com/data_structures_algorithms/images/linear_search.gif)


     for(int i =0; i< data.length;i++){
             if(data[i] ==key) 
                return i;
       }

### Binary Search O(log n)
    1. search on a sorted array 
    2. take the mid point & keep going left or right depending on where value is;
![binary](http://img.sparknotes.com/figures/3/33e4d2ca532ccbaba5e768cc575fbcde/binarray0.gif)

    int low =0;
    int high = size -1;
    while(high >= low){
        int middle = (low + high)/2;
        if (data[middle] == key)
               return true;
        else if(data[middle] < key)
               low = middle +1;
        else
               high =middle -1;
         }






