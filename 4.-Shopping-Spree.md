# Exercise: Encapsulation
# Shopping Spree
Create two classes: class **Person** and class **Product**. Each person should have a **name**, **money**, and a **bag of products**. Each product should have a **name** and a **price**. The **name cannot** be an **empty** string. **Money cannot** be a **negative** number. 

Create a program in which each command corresponds to a person buying a product. If the person can afford a product, add it to their bag. If a person doesn’t have enough money, print an appropriate message ("**{personName} can't afford {productName}**").

On the first two lines, you are given all people and all products. After all purchases, print every person in the order of appearance and all products that they have bought also in order of appearance. If nothing was bought, print the name of the person followed by "**Nothing bought**".
 
In case of invalid input (negative money Exception message: "**Money cannot be negative**") or an empty name (empty name Exception message: "**Name cannot be empty**") **break the program** with the appropriate message. See the examples below:
## Examples
Input|Output
-----|------
Peter=11;George=4<br>Bread=10;Milk=2;<br>Peter Bread<br>George Milk<br>George Milk<br>Peter Milk<br>END|Peter bought Bread<br>George bought Milk<br>George bought Milk<br>Peter can't afford Milk<br>Peter - Bread<br>George - Milk, Milk
Maria=0<br>Coffee=2<br>Maria Coffee<br>END|Maria can't afford Coffee<br>Maria - Nothing bought
John=-3<br>Peppers=1;Tomatoes=2;Cheese=3<br>John Peppers<br>John Tomatoes<br>John Cheese<br>END|Money cannot be negative