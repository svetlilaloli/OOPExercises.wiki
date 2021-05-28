# Exercise: Interfaces and Abstraction
# Explicit Interfaces
Create two interfaces **IResident** and **IPerson**. 

**IResident** should have a **name**, **country**, and a method **GetName()**. 

**IPerson** should have a **name**, an **age**, and a method **GetName()**. 

Create a class **Citizen** which implements **both** IResident and IPerson, **explicitly** declare that **IResident’s** GetName() method should return "**Mr/Ms/Mrs**" before the **name** while **IPerson’s** GetName() method should return only the **name**. 

You will receive lines of Citizen information from the console until the command "**End**" is received. Each will be in the format "**{name} {country} {age}**".

For each line create the corresponding Citizen and **print** his IPerson’s GetName() and his IResitent’s GetName().
## Examples
Input|Output
-----|------
PeterPetrov Bulgaria 20<br>End|PeterPetrov<br>Mr/Ms/Mrs PeterPetrov
GeorgeSmith Bulgaria 33<br>EricAnderson GreatBritain 28<br>PeterArmstrong USA 19<br>End|GeorgeSmith<br>Mr/Ms/Mrs GeorgeSmith<br>EricAnderson<br>Mr/Ms/Mrs EricAnderson<br>PeterArmstrong<br>Mr/Ms/Mrs PeterArmstrong