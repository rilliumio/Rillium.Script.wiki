Arguments can be passed into a script and accessed by calling `args[{index}]`.

## Single Argument
```cs
using Rillium.Script;

// Script expecting a single argument.
const string source = "var x = args[0]; x + 1;";

// Passing in a single argument (1).		
var result = Evaluator.Evaluate<int>(source, 1);
			
Console.WriteLine(result); // output: 2
```

## Many Arguments
```cs
using Rillium.Script;

// Script expecting two arguments.
const string source = "var x = args[0] + args[1]; x;";

// Passing in two arguments.		
var result = Evaluator.Evaluate<double>(source, 1.2, 1.5);
			
Console.WriteLine(result); // output: 2.7
```
Try it out: https://dotnetfiddle.net/lfOQ8c