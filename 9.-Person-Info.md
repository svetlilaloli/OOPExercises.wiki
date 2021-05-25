# Exercise: Interfaces and Abstraction
## 1. Define an Interface IPerson

Define an **interface IPerson** with properties for **Name** and **Age**. Define a **class Citizen** that implements **IPerson** and has a **constructor** which takes a **string name** and an **int age**.

Try to create a new Person like this:
```c#
string name = Console.ReadLine();
int age = int.Parse(Console.ReadLine());
IPerson person = new Citizen(name, age);
Console.WriteLine(person.Name);
Console.WriteLine(person.Age);
```
## Examples
Input|Output
-----|------
Peter<br>25|Peter<br>25

## 2. Multiple Implementation

Using the code from the previous task, define an **interface IIdentifiable** with a **string property Id** and an **interface IBirthable** with a **string property Birthdate** and implement them in the **Citizen** class. Rewrite the Citizen constructor to accept the new parameters.

Test your class like this:
```c#
string name = Console.ReadLine();
int age = int.Parse(Console.ReadLine());
string id = Console.ReadLine();
string birthdate = Console.ReadLine();
IIdentifiable identifiable = new Citizen(name, age,id, birthdate);
IBirthable birthable = new Citizen(name, age, id, birthdate);
Console.WriteLine(identifiable.Id);
Console.WriteLine(birthable.Birthdate);
```
## Examples
Input|Output
-----|------
Peter<br>25<br>9105152287<br>15/05/1991|9105152287<br>15/05/1991