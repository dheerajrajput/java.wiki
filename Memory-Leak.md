What is the different between shallow heap and retained heap?

https://www.perfmatrix.com/heap-dump-overview/

Refer to the below figure (Figure 02). Consider there is a heap memory in which 7 objects are present. The shallow heap (memory of individual object) of each object is 1byte. The retained heap of Object O4, O5, O6 and O7 will be 1byte because they do not hold a reference to any object. Now the calculation of retained heap of other objects is:

Retained Heap of O2: Object O2 holds the reference to O5 and O6. Hence the retained heap of O2 will be the sum of the shallow heap of self (O2), O5 and O6 which is 3bytes. (=1 + 1 + 1).
Retained Heap of O3: Object O3 holds the reference to O7. Hence the retained heap of O3 will be the sum of the shallow heap of self (O3) and O7 which is 2. (=1 + 1).
Retained Heap of O1: Object O1 holds the reference to O2, O3 and O4. In addition, O2 holds the reference to O5 and O6 and O3 holds the reference to O6. Hence the retained heap of O1 will be the sum of the shallow heap of self (O1), O2, O3, O4, O5, O6 and O7 which is 7. (= 1 + 1 + 1 + 1 + 1 + 1 + 1).


We can find out the main class using the denominator tree in eclipse memory analyzer.