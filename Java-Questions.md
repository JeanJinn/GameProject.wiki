1. Why is Java called the “Platform Independent Programming Language”?  
Because Java compiles source code into a bytecode that JVM can exececutes in every operating systems.

2. What is the difference between JDK and JRE?  
-Java Development Kit(JDK) is a software development tools for developing Java language, including compiler and Java Runtime Environment(JRE)  
-Java Runtime Environment(JRE) is a part of JDK. It is use for exececutes Java bytecode.

3. What are the primitive data types supported by Java? What is “Autoboxing and Unboxing”?  
Primitive data types are  
- byte  
- short  
- int  
- long  
- float  
- double  
- boolean  
- char  
Autoboxing is a convert of primitive data types into an object.  
Unboxing is a convert of an object into primitive data types.   
4. What does the “static” keyword as seen in “public static void main(String[] args)” mean?  
Static is a special keyword that make this method can be called without creating an instance.

5. Why can’t you access “non-static variables” in the “static” context?  
Because non-static variables are fixed when we created static contex

6. What is a constructor? What does a “default constructor” look like?  
Constructor is a special method that have a same name as a class. It used for set an object's members. Default constructor is a constructor with no argument.  
     public Student(){  
     }  

7. What is the difference between String s1 = new String(“CSC105”); and String s2 = “CSC105”;?  
s1 is creates a new object to the memory address but s2 is point to the String value "CSC105".

8. What is the difference between the “==” operator and the “equals” method?  
"==" operator compares between object's location in the memory.  
equals() compare between object's value.

9. What is the difference between the “String”, “StringBuilder”, and “StringBuffer” classes?  
String class can't be modified but StringBuilder and StringBuffer can. String and StringBuffer are safe from thread but StringBuilder is faster than others.

10. What is the difference between the “final” keyword and the “finally” keyword?  
"final" keyword is defined that can't be inherited, overridden and can't be changed.  
"finally" keyword make code will be executed whether exception is handled or not.

11. What are Java’s “enum” classes?  
enum class is a class that contains set of constants.

12. What are the basic “Interfaces” of the Java Collections Framework (JCF)?  
The basic interfaces of the JCF are  
- collection  
- set  
- list  
- queue  
- dequeue  
- map  
- sortedSet  
- sortedMap
