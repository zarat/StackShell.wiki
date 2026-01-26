# Dictionary

```Javascript
var Console;
var Dict;

function main()
{
    Console = clr("System.Console", []);

    Dict = clr(
        "System.Collections.Generic.Dictionary`2[System.String,System.Object]",
        []
    );

    // hinzufügen
    Dict.Add("a", 1);
    Dict.Add("b", "hello");

    // lesen
    Console.WriteLine(Dict.get_Item("a"));
    Console.WriteLine(Dict.get_Item("b"));

    // überschreiben
    Dict.set_Item("a", 99);
    Console.WriteLine(Dict.get_Item("a"));

    // exists?
    Console.WriteLine(Dict.ContainsKey("a")); // true
    Console.WriteLine(Dict.ContainsKey("x")); // false

    // löschen
    Dict.Remove("a");
    Console.WriteLine(Dict.ContainsKey("a")); // false
}
```

# HashTable

```Javascript
var Console;
var Map;

function main()
{
    Console = clr("System.Console", []);
    Map     = clr("System.Collections.Hashtable", []);

    // hinzufügen
    Map.Add("a", 1);
    Map.Add("b", "hello");

    // lesen
    Console.WriteLine(Map.get_Item("a"));
    Console.WriteLine(Map.get_Item("b"));

    // überschreiben
    Map.set_Item("a", 42);
    Console.WriteLine(Map.get_Item("a"));

    // exists?
    Console.WriteLine(Map.ContainsKey("a")); // true
    Console.WriteLine(Map.ContainsKey("x")); // false

    // löschen
    Map.Remove("a");
    Console.WriteLine(Map.ContainsKey("a")); // false
}
```