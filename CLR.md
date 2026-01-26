# Dictionary

```Javascript
var Console;
var Dict;

function main()
{
    // pass [] instead of false
    Console = clr("System.Console", []);

    // correct CLR name: Dictionary`2[TKey,TValue]
    Dict = clr("System.Collections.Generic.Dictionary`2[System.String,System.String]", []);

    Dict.Add("x", "Manuel");

    // read value (safe option)
    Console.WriteLine(Dict.get_Item("x"));
}
```