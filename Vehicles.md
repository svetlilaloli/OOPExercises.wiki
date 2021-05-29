# Exercises: Polymorphism
# 1. Vehicles
Write a program that models two vehicles (a **Car** and a **Truck**) and simulates **driving** and **refueling** them. 

**Car** and **truck** both have **fuel quantity**, **fuel consumption** in liters per km and can be **driven** a given **distance** and **refueled** with a given **amount** of fuel. It's summer, so both vehicles use air conditioners, and their **fuel consumption per km** is **increased by 0.9** liters for the **car** and **by 1.6** liters for the **truck**. Also, the truck has a tiny hole in its tank and when it’s refueled it keeps only **95%** of the given fuel. The car has no problems and adds all the given fuel to its tank. If a vehicle cannot travel the given distance, its fuel does not change.
## Input
- On the **first** line – information about the car in the format: "**Car {fuel quantity} {liters per km}**"
- On the **second** line – info about the truck in the format: "**Truck {fuel quantity} {liters per km}**"
- On the **third** line – the number of commands **N** that will be given on the next N lines
- On the next **N** lines – commands in the format:

**"Drive Car {distance}"**<br>
**"Drive Truck {distance}"**<br>
**"Refuel Car {liters}"**<br>
**"Refuel Truck {liters}"**
## Output
- After each Drive command, if there was enough fuel, print on the console a message in the format:

"**Car/Truck travelled {distance} km**"
- If there was not enough fuel, print: "Car/Truck needs refueling"
- After the End command, print the remaining fuel for both the car and the truck, rounded to 2 digits after the floating point in the format:

**"Car: {liters}"**<br>
**"Truck: {liters}"**
 
## Examples
Input|Output
-----|------
Car 15 0.3<br>Truck 100 0.9<br>4<br>Drive Car 9<br>Drive Car 30<br>Refuel Car 50<br>Drive Truck 10|Car travelled 9 km<br>Car needs refueling<br>Truck travelled 10 km<br>Car: 54.20<br>Truck: 75.00
Car 30.4 0.4<br>Truck 99.34 0.9<br>5<br>Drive Car 500<br>Drive Car 13.5<br>Refuel Truck 10.300<br>Drive Truck 56.2<br>Refuel Car 100.2|Car needs refueling<br>Car travelled 13.5 km<br>Truck needs refueling<br>Car: 113.05<br>Truck: 109.13

# 2. Vehicles Extension
Use your solution of the previous task for the starting point and add more functionality. Add a new vehicle – **Bus**. Add to every vehicle a new property – **tank capacity**. A vehicle cannot **start with** or **refuel** above its tank capacity.

If you try to **add** more fuel to the tank than the available space, print on the console "**Cannot fit {fuel amount} fuel in the tank**" and do not add any fuel in the vehicle’s tank. If you try to **create** a vehicle with more fuel than its tank capacity, create it but start with an **empty** tank.

Add a new command for the bus. You can drive the bus with or without people. With people, the air-conditioner is turned on and its fuel consumption per kilometer is **increased by 1.4 liters**. If there are no people on the bus, the air-conditioner is turned off and does not increase the fuel consumption.

Finally, add validation for the amount of fuel given to the **Refuel command** – if it is **0 or negative**, print "**Fuel must be a positive number**".
## Input
- On the first **three** lines you will receive information about the vehicles in the format:

**"Vehicle {initial fuel quantity} {liters per km} {tank capacity}"**
- On the fourth line – the number of commands **N** that will be given on the next N lines
- On the next **N** lines – commands in format:

**"Drive Car {distance}"**<br>
**"Drive Truck {distance}"**<br>
**"Drive Bus {distance}"**<br>
**"DriveEmpty Bus {distance}"**<br>
**"Refuel Car {liters}"**<br>
**"Refuel Truck {liters}"**<br>
**"Refuel Bus {liters}"**
## Output
- After each Drive command, if there was enough fuel, print on the console a message in the format:

**"Car/Truck/Bus travelled {distance} km"**
- If there was not enough fuel, print:

**"Car/Truck/Bus needs refueling"**
- If you try to refuel with an amount ≤ 0 print:

**"Fuel must be a positive number"**
- If the given fuel cannot fit in the tank, print:

**"Cannot fit {fuel amount} fuel in the tank"**
- After the End command, print the remaining fuel for all vehicles, rounded to 2 digits after the floating point in the format:

**"Car: {liters}"**<br>
**"Truck: {liters}"**<br>
**"Bus: {liters}"**
## Example
Input|Output
-----|------
Car 30 0.04 70<br>Truck 100 0.5 300<br>Bus 40 0.3 150<br>8<br>Refuel Car -10<br>Refuel Truck 0<br>Refuel Car 10<br>Refuel Car 300<br>Drive Bus 10<br>Refuel Bus 1000<br>DriveEmpty Bus 100<br>Refuel Truck 1000|Fuel must be a positive number<br>Fuel must be a positive number<br>Cannot fit 300 fuel in the tank<br>Bus travelled 10 km<br>Cannot fit 1000 fuel in the tank<br>Bus needs refueling<br>Cannot fit 1000 fuel in the tank<br>Car: 40.00<br>Truck: 100.00<br>Bus: 23.00