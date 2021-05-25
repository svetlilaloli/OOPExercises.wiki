# Lab: Encapsulation
## 1. Sort Persons by Name and Age
Create a class **Person**, which should have **public properties** with **private setters** for:
- FirstName: string
- LastName: string
- Age: int
- ToString(): string - override

You should be able to use the class like this:
```c#
public static void Main()
{
    var lines = int.Parse(Console.ReadLine());
    var persons = new List<Person>();
    for (int i = 0; i < lines; i++)
    {
        var cmdArgs = Console.ReadLine().Split();
        var person = new Person(cmdArgs[0], cmdArgs[1], int.Parse(cmdArgs[2]));
        persons.Add(person);
    }

    persons.OrderBy(p => p.FirstName)
           .ThenBy(p => p.Age)
           .ToList()
           .ForEach(p => Console.WriteLine(p.ToString()));
}
```
## Examples
Input|Output
-----|------
5<br>Asen Ivanov 65<br>Boiko Borisov 57<br>Ventsislav Ivanov 27<br>Asen Harizanoov 44<br>Boiko Angelov 35|Asen Harizanoov is 44 years old.<br>Asen Ivanov is 65 years old.<br>Boiko Angelov is 35 years old.<br>Boiko Borisov is 57 years old.<br>Ventsislav Ivanov is 27 years old.<br>
## 2. Salary Increase
Create objects of the class Person. Read their name, age, and salary from the console. Read the percentage of the bonus to every Person's salary. People younger than 30 get half the increase. Expand **Person** from the previous task.

New properties and methods:
- Salary: decimal 
- IncreaseSalary(decimal percentage)

You should be able to use the class like this:
```c#
var lines = int.Parse(Console.ReadLine());
var persons = new List<Person>();
for (int i = 0; i < lines; i++)
{
    var cmdArgs = Console.ReadLine().Split();
    var person = new Person(cmdArgs[0], 
                            cmdArgs[1],
                            int.Parse(cmdArgs[2]), 
                            decimal.Parse(cmdArgs[3]));

    persons.Add(person);
}
var parcentage = decimal.Parse(Console.ReadLine());
persons.ForEach(p => p.IncreaseSalary(parcentage));
persons.ForEach(p => Console.WriteLine(p.ToString()));
```
## Examples
Input|Output
-----|------
5<br>Asen Ivanov 65 2200<br>Boiko Borisov 57 3333<br>Ventsislav Ivanov 27 600<br>Asen Harizanoov 44 666.66<br>Boiko Angelov 35 559.4<br>20|Asen Ivanov receives 2640.00 leva.<br>Boiko Borisov receives 3999.60 leva.<br>Ventsislav Ivanov receives 660.00 leva.<br>Asen Harizanoov receives 799.99 leva.<br>Boiko Angelov receives 671.28 leva.
## 3. Validation of Data
Expand **Person** with proper validation for every field:
- Name must be at least 3 symbols
- Age must not be zero or negative
- Salary can't be less than 460 (decimal)

Print proper messages to the user:
- "Age cannot be zero or a negative integer!"
- "First name cannot contain fewer than 3 symbols!"
- "Last name cannot contain fewer than 3 symbols!"
- "Salary cannot be less than 460 leva!"

Use **ArgumentExeption** with the listed message.
## Examples
Input|Output
-----|------
5<br>Asen Ivanov -6 2200<br>B Borisov 57 3333<br>Ventsislav Ivanov 27 600<br>Asen H 44 666.66<br>Boiko Angelov 35 300<br>20|Age cannot be zero or a negative integer!<br>First name cannot contain fewer than 3 symbols!<br>Last name cannot contain fewer than 3 symbols!<br>Salary cannot be less than 460 leva!<br>Ventsislav Ivanov gets 660.00 leva.
## 4. First and Reserve Team
Create a **Team** class. Add to this team all of the people you have received. Those who are younger than 40 go to the first team, others go to the reserve team. At the end print the sizes of the first and the reserved team.

The class should have **private fields** for:
- name: string
- firstTeam: List<Person>
- reserveTeam: List<Person>

The class should have **constructors**:
- Team(string name)

The class should also have **public properties** for:
- FirstTeam: List<Person> (read only!)
- ReserveTeam: List<Person> (read only!)

And a **method** for **adding players**:
- AddPlayer(Person person): void

You should be able to use the class like this:
```c#
Team team = new Team("SoftUni");

foreach (Person person in persons)
{
    team.AddPlayer(person);
}
```
You should **NOT** be able to use the class like this:
```c#
Team team = new Team("SoftUni");

foreach (Person person in persons)
{
    if(person.Age < 40)
    {
        team.FirstTeam.Add(person);
    }
    else
    {
        team.ReserveTeam(person);
    }
}
```
## Examples
Input|Output
-----|------
5<br>Asen Ivanov 20 2200<br>Boiko Borisov 57 3333<br>Ventsislav Ivanov 27 600<br>Grigor Dimitrov 25 666.66<br>Boiko Angelov 35 555|First team has 4 players.<br>Reserve team has 1 players.