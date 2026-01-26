# Dictionary

```Javascript
var Console;
var Dict;

function main()
{
    Console = clr("System.Console", []);

    Dict = clr("System.Collections.Generic.Dictionary`2[System.String,System.String]", []);

    Dict.Add("x", "Manuel");

    Console.WriteLine(Dict.get_Item("x"));
}
```