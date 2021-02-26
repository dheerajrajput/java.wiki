### Different ways to get the class class object?
```java
//There are three ways to get the class object
//1- using class name
 Class c1 = TestingReflection.class;
//2 - using object
 Class c2 = (new TestingReflection()).getClass();
//3 -  from the string
 Class c3 = Class.forName("org.data.structure.TestingReflection");
```

### What is class class object?

Class class is a special class in java. There is no constructor in this class and it's being created by JVM when we load the class in JVM. so when class loader load the class, JVM creates the class class object for the respective class and you can access it using class name.

## Fields 

### How to access public, private and protected fields of a class?
```java
System.out.println(Arrays.asList(c1.getDeclaredFields()));
```

### How to access only public fields of current class (not inherited class)
```java
for (Field field : c1.getDeclaredFields()) {
            if (Modifier.isPublic(field.getModifiers()))
                System.out.println(field + "is public");
            if (Modifier.isPrivate(field.getModifiers()))
                System.out.println(field + "is private");
            if (Modifier.isProtected(field.getModifiers()))
                System.out.println(field + "is protected");
}
```

### How to access private field of super class?

```java
//Getting fields of super class.
Class c = SameThing.class;
Class s = c.getSuperclass();
//Getting public/protected/private fields of this class
for (Field field : s.getDeclaredFields()) {
   if (Modifier.isPrivate(field.getModifiers()))
         System.out.println(field + " is private");
   }
```


### Different ways to create object in java?

```java
//Creating instance default constructor
SameThing sm1 = (SameThing) c.newInstance();
System.out.println(sm1.nameT);

//Creating instance constructor with arguments
Constructor cons = c.getConstructor(String.class);
SameThing sm2= (SameThing) cons.newInstance("HELLO");
System.out.println(sm2.nameT);

//Creating instance from private constructor
Constructor c2 = c.getDeclaredConstructor(Integer.class);
c2.setAccessible(true);
SameThing sm3= (SameThing) c2.newInstance(12);
System.out.println(sm3.idT);
```
### Program to get getter and setter methods in a class?
### How to create object of a generic class?
