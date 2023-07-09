Rillium.Script can evaluate simple math expressions without declaring any variables, for example `1 + 2 * 3` is a valid expression. The same result can also be achieved using variables such: `var a = 1; var b = 2; var c = 3; return a + b * c;`

> <picture>
>   <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Mqxx/GitHub-Markdown/main/blockquotes/badge/light-theme/info.svg">
>   <img alt="Info" src="https://raw.githubusercontent.com/Mqxx/GitHub-Markdown/main/blockquotes/badge/dark-theme/info.svg">
> </picture><br>
>
> See the Rillium.Script nuget package https://www.nuget.org/packages/Rillium.Script

Take a look at the c#:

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