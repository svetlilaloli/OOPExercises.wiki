# Lab: Reflection and Attributes
# 1. Stealer
Add the Hacker class from the box below to your project.
```c#
public class Hacker
{
    public string username = "securityGod82";
    private string password = "mySuperSecretPassw0rd";

    public string Password
    {
        get => this.password;
        set => this.password = value;
    }

    private int Id { get; set; }

    public double BankAccountBalance { get; private set; }

    public void DownloadAllBankAccountsInTheWorld()
    {        
    }
}
```
There is a really nasty hacker, but not so wise though. He is trying to steal a big amount of money and transfer it to his own account. The police are after him but they need a professional… Correct - this is you!

You have the information that this hacker is keeping some of his info in private fields. Create a new class named **Spy** and add inside a method called - **StealFieldInfo**, which receives:
- string - the name of the class to investigate
- array of string - names of the fields to investigate

After finding the fields, you must print on the console:<br>
"**Class under investigation: {nameOfTheClass}**"

On the next lines, print info about each field in the following format:<br>
"**{filedName} = {fieldValue}**"

Use StringBuilder to concatenate the answer. Don’t change anything in Hacker class!
In your Main() method, you should be able to check your program with the current piece of code.
```c#
Spy spy = new Spy();
string result = spy.StealFieldInfo("Stealer.Hacker", "username", "password");
Console.WriteLine(result);
```
## Example
|Output|
|------|
Class under investigation: Stealer.Hacker<br>username = securityGod82<br>password = mySuperSecretPassw0rd

# 2. High-Quality Mistakes
You are already an expert on High-Quality Code, so you know what kind of access modifiers must be set to the members of a class. You should have noticed that our hacker is not familiar with these concepts.

Create a method inside your Spy class called - **AnalyzeAccessModifiers(string className)**. Check all of the **fields** and **methods** access modifiers. Print on the console all of the mistakes in the format:
- Fields<br>
**{fieldName} must be private!**
- Getters<br>
**{methodName} have to be public!**
- Setters<br>
**{methodName} have to be private!**

Use **StringBuilder** to concatenate the answer. Don’t change anything in Hacker class!
In your Main() method you should be able to check your program with the current piece of code.
```c#
Spy spy = new Spy();
string result = spy.AnalyzeAccessModifiers("Stealer.Hacker");
Console.WriteLine(result); 
```
## Example
NOTE: The order of your output may differ based on your solution logic.
|Output|
|------|
username must be private!<br>get_Id have to be public!<br>set_Password have to be private!

# 3. Mission Private Impossible
It’s time to see what this hacker you are dealing with aims to do.  Create a method inside your Spy class called - **RevealPrivateMethods(string className)**. Print all private methods in the following format:

**All Private Methods of Class: {className}**<br>
**Base Class: {baseClassName}**

On the next lines, print found **method’s names** each on a new line. Use **StringBuilder** to concatenate the answer. Don’t change anything in Hacker class! In your Main() method, you should be able to check your program with the current piece of code.
```c#
Spy spy = new Spy();
string result = spy.RevealPrivateMethods("Stealer.Hacker");
Console.WriteLine(result);
```
## Example
NOTE: The order of your output may differ based on your solution logic.
|Output|
|------|
All Private Methods of Class: Stealer.Hacker<br>Base Class: Object<br>get_Id<br>set_Id<br>set_BankAccountBalance<br>MemberwiseClone<br>Finalize
# 4. Collector
Use reflection to get all **Hacker**'s methods. Then prepare an algorithm that will recognize which methods are **getters** and **setters**.

Print to console each getter on a new line in the format:<br>
"**{name} will return {Return Type}**"

Then print all of the setters in the format:<br>
"**{name} will set field of {Parameter Type}**"

Use StringBuilder to concatenate the answer. Don’t change anything in Hacker class!
In your Main() method you should be able to check your program with the current piece of code.
```c#
Spy spy = new Spy();
string result = spy.CollectGettersAndSetters("Stealer.Hacker");
Console.WriteLine(result);
```
## Example
|Output|
|------|
get_Password will return System.String<br>get_Id will return System.Int32<br>get_BankAccountBalance will return System.Double<br>set_Password will set field of System.String<br>set_Id will set field of System.Int32<br>set_BankAccountBalance will set field of System.Double