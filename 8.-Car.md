# Lab: Interfaces and Abstraction
# Car
Build a hierarchy of interfaces and classes:
|ICar|
|----|
|+Model: string<br>+Colour: string<br>+Start(): string<br>+Stop(): string|

|IElectricCar|
|------------|
|+Battery: int|

|Seat : ICar|
|-----------|
|+ToString(): string|

|Tesla : ICar, IElectricCar|
|--------------------------|
|+ToString(): string|

Your hierarchy must be used with this code:
```c#
ICar seat = new Seat("Leon", "Grey");
ICar tesla = new Tesla("Model 3", "Red", 2);

Console.WriteLine(seat.ToString());
Console.WriteLine(tesla.ToString());
```
## Examples
|Output|
|------|
Grey Seat Leon<br>Engine start<br>Breaaak!
Red Tesla Model 3 with 2 Batteries<br>Engine start<br>Breaaak!