# Exercise: Interfaces and Abstraction
## 1. Border Control
It’s the future, you’re the ruler of a totalitarian dystopian society inhabited by citizens and robots, since you’re afraid of rebellions you decide to implement strict control of who enters your city. Your soldiers check the Ids of everyone who enters and leaves.

You will receive an unknown amount of lines from the console **until** the command "**End**" is received, on each line, there will be a piece of information for either a citizen or a robot who tries to **enter** your city in the format: "**{name} {age} {id}**" for citizens and "**{model} {id}**" for robots. After the "**End**" command, on the next line, you will receive a single number representing the **last digits** of fake ids, all citizens or robots whose **Id** ends with the specified digits must be **detained**.

The output of your program should consist of all detained Ids each on a separate line in the order of input.
### Input
The input comes from the console. Every commands’ parameters before the command "End" will be separated by a **single space**.
### Examples
Input|Output
-----|------
Peter 22 9010101122<br>MK-13 558833251<br>MK-12 33283122<br>End<br>122|9010101122<br>33283122
Teo 31 7801211340<br>Peter 29 8007181534<br>IV-228 999999<br>Sam 54 3401018380<br>KKK-666 80808080<br>End<br>340|7801211340

## 2. Birthday Celebrations
It is a well-known fact that people celebrate birthdays, it is also known that some people also celebrate their pets’ birthdays. Extend the program from your last task to add **birthdates** to citizens and include a class **Pet**, pets have a **name** and a **birthdate**. Encompass repeated functionality into interfaces and implement them in your classes. 

You will receive from the console an unknown amount of lines. Until the command "**End**" is received, each line will contain information in one of the following formats "**Citizen {name} {age} {id} {birthdate}**" for Citizen, "**Robot {model} {id}**" for Robot or "**Pet {name} {birthdate}**" for Pet. After the "**End**" command on the next line, you will receive a single number representing a specific year, your task is to print all birthdates (of both Citizen and Pet) in that year in the format **day/month/year** in the order of input.
### Examples
Input|Output
-----|------
Citizen Peter 22 9010101122 10/10/1990<br>Pet Sharo 13/11/2005<br>Robot MK-13 558833251<br>End<br>1990|10/10/1990
Citizen Stam 16 0041018380 01/01/2000<br>Robot MK-10 12345678<br>Robot PP-09 00000001<br>Pet Topcho 24/12/2000<br>Pet Rex 12/06/2002<br>End<br>2000|01/01/2000<br>24/12/2000
Robot VV-XYZ 11213141<br>Citizen Corso 35 7903210713 21/03/1979<br>Citizen Kane 40 7409073566 07/09/1974<br>End<br>1975|[empty output]

## 3. Food Shortage
Your totalitarian dystopian society suffers a shortage of food, so many rebels appear. Extend the code from your previous task with new functionality to solve this task.

Define a class **Rebel** which has a **name**, **age**, and **group** (string), names are **unique** - there will never be 2 Rebels/Citizens or a Rebel and Citizen with the same name. Define an interface **IBuyer** which defines a method **BuyFood()** and an integer property **Food**. Implement the **IBuyer** interface in the **Citizen** and **Rebel** class, both Rebels and Citizens start with **0 food**, when a **Rebel** buys food their Food increases **by 5**, when a **Citizen** buys food their Food increases **by 10**.

On the first line of the input you will receive an integer **N** - the number of people, on each of the next N lines you will receive information in one of the following formats "**{name} {age} {id} {birthdate}**" for a **Citizen** or "**{name} {age} {group}**" for a **Rebel**. After the N lines, until the command "**End**" is received, you will receive names of people who bought food, each on a new line. Note that not all names may be valid, in case of an incorrect name - nothing should happen.  
### Output
The output consists of only one line on which you should print the **total amount of food purchased**.
### Examples
Input|Output
-----|------
2<br>Peter 25 8904041303 04/04/1989<br>Stan 27 WildMonkeys<br>Peter<br>George<br>Peter<br>End|20
4<br>Stam 23 TheSwarm<br>Ton 44 7308185527 18/08/1973<br>George 31 Terrorists<br>Pen 27 881222212 22/12/1988<br>John<br>George<br>John<br>Joro<br>Stam<br>Pen<br>End|20