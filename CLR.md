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

# HashTable

```Javascript
var Console;
var Map;

function main()
{
    Console = clr("System.Console", []);
    Map = clr("System.Collections.Hashtable", []);

    Map.Add("x", "Manuel");
    Map.Add("n", 42);

    Console.WriteLine(Map.get_Item("x"));
    Console.WriteLine(Map.get_Item("n"));
}
```