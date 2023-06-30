Welcome to the Rillium.Script wiki!

[![Rillium.Script](https://img.shields.io/nuget/v/Rillium.Script.svg?color=blue)](https://www.nuget.org/packages/Rillium.Script)

## Getting Started
```cs
using Rillium.Script;

// Evaluate the script and specify the desired return type (in this case int)
int x = Evaluator.Evaluate<int>("var x = 1; return x;");
Console.WriteLine(x); // 1

// When the return is omitted the last expression evaluated is returned;
int y = Evaluator.Evaluate<int>("var x = 1; x;");
Console.WriteLine(y); // 1

// Another example of an implied return;
double z = Evaluator.Evaluate<double>("1.5 * 2.0 + 3.0 / 2.0");
Console.WriteLine(z); // 4.5
```
Try it out: https://dotnetfiddle.net/WfQaW6

## Features
* Syntax is similar to c# working with primitive types.
* Inject runtime [arguments](https://github.com/rilliumio/Rillium.Script/wiki/Arguments) into script constants.