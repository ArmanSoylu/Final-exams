# Programming exams

![C#](https://img.shields.io/badge/C%23-512BD4?logo=dotnet&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black) ![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)

My final exam solutions for two university courses: multi-paradigm programming languages (MPL) and object-oriented programming (OOP).

## MPL: one task in three languages

All prime numbers in a range entered by the user.

| Language | File | Checks divisors up to |
|---|---|---|
| C# | [`Program.cs`](C%23/Csharp_Final/Csharp_Final/Program.cs) | n / 2 |
| JavaScript | [`Javascript_Final.js`](JavaScript/Javascript_Final.js) | n − 1 |
| Python | [`pyhton final exam.py`](Pyhton/pyhton%20final%20exam.py) | n − 1 |

The JavaScript version uses `prompt` and runs in the browser console.

**Evaluation:** all three are correct for positive ranges but do more work than needed. Checking divisors up to √n is enough, and for long ranges the sieve of Eratosthenes is much faster. The C# version also prints 0 if the range includes it.

## OOP: smartphones

An abstract class `Smartphone` with the subclasses `iphone` and `Samsung`. The classes are in a [library](OOP/smartphone_library/smartphone_library/smartphone_ab.cs), used by a separate [console program](OOP/smartphone_main/smartphone_main/Program.cs).

**Evaluation:** it shows abstraction, inheritance and encapsulation across two projects. `GetOS`, `GetBattery` and `GetWeather` exist in both subclasses and would fit better in the base class.
