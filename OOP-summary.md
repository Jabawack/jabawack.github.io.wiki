**Abstraction**
* use simple things to represent complexity
* objects, classes, and variables represent more complex underlying code and data

**Encapsulation**.
* keep fields within a class private
* provide access to them via public methods
* This way, we can re-use objects like code components or variables without allowing open access to the data system-wide

//save as Student.java
package com.javatpoint;
public class Student {
 private String name;
 public String getName() {
  return name;
 }
 public void setName(String name) {
  this.name = name
 }
}
//save as Test.java
package com.javatpoint;
class Test {
 public static void main(String[] args) {
  Student s = new Student();
  s.setName(“TK”);
  System.out.println(s.getName());
 }
}

**Inheritance**
* let programmers create new classes that share some of the attributes of existing classes
* let us build on previous work without reinventing the wheel.
* subclass(or child class) **extends(inherits)** from the parent class

**Polymorphism**
* use the same word to mean different things in different contexts
* method overloading :
  * when different meanings are implied by the code itself
  * a single method name might work in different ways depending on what arguments are passed to it
* method overriding:
  * when the different meanings are implied by the values of the supplied variables
  * Allow a programmer to use one method in different ways depending on whether it’s invoked by an object of the parent class or an object of the child class