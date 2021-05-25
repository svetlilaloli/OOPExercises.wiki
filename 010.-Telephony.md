# Exercise: Interfaces and Abstraction
# Telephony

You should have a model **Smartphone** and two separate functionalities, which your Smartphone has - to **call** other phones and to **browse** the world wide web. You should also have a model **StationaryPhone** and one functionality which your StationaryPhone has – to **call** other phones. You should end up with two classes and two interfaces.
## Input
The input comes from the console. It will hold two lines:
- First line: **phone numbers** to call (string), separated by **spaces**.
- Second line: **sites** to visit (string), separated by **spaces**.
## Output
- First, call all numbers in the order of input then browse all sites in order of input
- The functionality of calling phones is printing on the console the number which is being called
    - If the number is 10 digits long, you are making a call from your smartphone and you print:
**Calling... {number}**
    - If the number is 7 digits long, you are making a call from your stationary phone and you print:
**Dialing... {number}**
- The functionality of the browser should print on the console the site in the format:
**Browsing: {site}!**
- If there is a number in the input of the URLs, print: "**Invalid URL!**" and continue printing the rest of the URLs.
- If there is a character different from a digit in a number, print: "**Invalid number!**" and continue to the next number.
## Constraints
- Each site's URL should consist only of letters and symbols (No digits are allowed in the URL address)
- The phone numbers will always be 7 or 10 digits long
## Examples
Input|Output
-----|------
0882134215 0882134333 0899213421 0558123 3333123<br>ht<span>tp://</span>softuni.bg ht<span>tp://</span>youtube.com ht<span>tp://</span>www.g00gle.com|Calling... 0882134215<br>Calling... 0882134333<br>Calling... 0899213421<br>Dialing... 0558123<br>Dialing... 3333123<br>Browsing: ht<span>tp://</span>softuni.bg!<br>Browsing: ht<span>tp://</span>youtube.com!<br>Invalid URL!