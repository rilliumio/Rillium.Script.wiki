## First Step
Use NuGet to integrate and stay up-to-date with the latest version of Rillium.Script:
https://www.nuget.org/packages/Rillium.Script

## Evaluating Expressions
Rillium.Script can evaluate simple math expressions without declaring any [variables](https://github.com/rilliumio/Rillium.Script/wiki/Variables), for example `1 + 2 * 3` is a valid expression. The same result can also be achieved using variables such:
```ts
var a = 1;
var b = 2;
var c = 3;
return a + b * c;
```

Take a look at the following c# example:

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
Try it out: https://dotnetfiddle.net/sVTo04

## Continue
In the above example, variables are initialized from within the script. You can also pass in [arguments](https://github.com/rilliumio/Rillium.Script/wiki/Arguments) when evaluating the script.
