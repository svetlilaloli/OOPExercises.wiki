# Lab: Reflection and Attributes
# 1. Create Attribute
Create attribute **Author** with a string element called **name**, that:
- Can be used over classes and methods
- Allow multiple attributes of the same type
## Examples
```c#
StartUp.cs
[Author("SomeName")]
class StartUp
{
    [Author("AnotherName")]
    static void Main(string[] args)
    {
    }
}
```  
# 2. Code Tracker
Create a class **Tracker** with a method: **void PrintMethodsByAuthor()**.

The method above should print on the console information about each method that is written by someone. You should print the information about the method and its creator in the following format: "**{methodName} is written by {authorName}**". You should be able to call your method and see the output of it as in the example below.
## Examples
```c#
StartUp.cs
[Author("SomeName")]
class StartUp
{
    [Author("AnotherName")]
    static void Main(string[] args)
    {
        var tracker = new Tracker();
        tracker.PrintMethodsByAuthor();
    }
}
```
|Output|
|------|
Main is written by AnotherName