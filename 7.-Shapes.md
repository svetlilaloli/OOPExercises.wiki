# Lab: Interfaces and Abstraction
# Shapes
Build a hierarchy of interfaces and classes: 
|IDrawable|
|---------|
|+Draw()|

|Circle|
|------|
|-radius: Integer|

|Rectangle|
|---------|
|-width: Integer<br>-height: Integer|

You should be able to use the class like this:
```C#
var radius = int.Parse(Console.ReadLine());
IDrawable circle = new Circle(radius);

var width = int.Parse(Console.ReadLine());
var height = int.Parse(Console.ReadLine());
IDrawable rect = new Rectangle(width, height);

circle.Draw();
rect.Draw();
```
## Examples
Input|Output
-----|------
3<br>4<br>5|&nbsp;&nbsp;&nbsp;\*\*\*\*\*\*\*&nbsp;&nbsp;&nbsp;<br>&nbsp;\*\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*\*&nbsp;<br>\*\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*\*<br>\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*<br>\*\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*\*<br>&nbsp;\*\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*\*&nbsp;<br>&nbsp;&nbsp;&nbsp;\*\*\*\*\*\*\*&nbsp;&nbsp;&nbsp;<br>\*\*\*\*<br>\*&nbsp;&nbsp;&nbsp;\*<br>\*&nbsp;&nbsp;&nbsp;\*<br>\*&nbsp;&nbsp;&nbsp;\*<br>\*\*\*\*
