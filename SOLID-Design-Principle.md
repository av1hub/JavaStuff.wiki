Solid Design principle helps to make your code loosely couple (not tightly couple). Loosely couple code are easy maintainable,reusable, stable and flexible. 

1- Single responsibility Principle - Good example would be you have call which is like employee on-boarding stuff like register user, update users or other details. You have add a method send user emails. Now there could be scenario where email needs not to be send so ideally it should be moved to some other class with email behavior or something else. and this class or other class can implement that class to send email.

2- Open Close Principle - class, functions are open for extension but close for modification. 

3- Liskove substitutions - Super-Sub class relation should be like that subclass (child) can be substitutable by super class (parent).  the reason is if lets suppose you have class Rectangular with method set width and set height. and you have extended a class Square from this class. Now for square both width and height are same. Now lets support you had one method where you were passing fun(Rectangular rec) -- but here if you are passing square object .. at implementation level use can think of rectangle and it will change the behavior of square.

4- Interface segregation

5- Dependency inversion - High-level class/module should not dependent of low-level class moduel. Both depend on Abstraction. Abstraction should not be dependent on details, details should depend on Abstraction.
https://dzone.com/articles/solid-principles-dependency-inversion-principle
 