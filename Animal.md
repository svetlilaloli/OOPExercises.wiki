# Lab: Polymorphism
# Animal
Create a class **Animal**, which holds two fields:
- name: string
- favouriteFood: string

Animal has one **virtual** method **ExplainSelf()**: string.

You should add two new classes - **Cat** and **Dog**. **Override** the **ExplainSelf()** method by adding the corresponding animal sound on a new line. (Look at examples below) 

You should be able to use the class like this:
```c#
Animal cat = new Cat("Maria", "Whiskas");
Animal dog = new Dog("Rex", "Meat");

Console.WriteLine(cat.ExplainSelf());
Console.WriteLine(dog.ExplainSelf());
```
## Examples
|Output|
|------|
I am Maria and my fovourite food is Whiskas<br>MEEOW
I am Rex and my fovourite food is Meat<br>DJAAF