## Constructor

#### Constructor chaining : 

Constructor always calls the constructor of parent class. Compiler will give you an error if it does not find  constructor (like you have made the constructor private)

#### General findings :+1: 

JMV initialize the instant fields after calling the parent constructor, so if you are creating the object of same class in the instance field you will get the stack overflow error.

## Singleton

Question -1 How many ways are there to create object of class?

Answer -1 :

- Constructor
- Reflection
- Seriliazation
- Inheritance
- Clone




