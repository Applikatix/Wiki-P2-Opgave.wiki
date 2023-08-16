I grundlæggende programmering lærte vi de basale principer i programmering med C#...
# Målpinde
1. Eleven kan anvende et programmeringssprog til at udarbejde mindre konsol programmer, herunder fejlfinde og teste dem (overordnet mål som punkt 1-12 dækker).
2. Eleven kan vælge en hensigtsmæssig datatype til en opgave.
3. Eleven kan oprette og gøre brug af både enkelt og multidimensionelle arrays.
4. Eleven kan erklære og anvende simple metoder.
5. Eleven kan diagrammere sit arbejde.
6. Eleven kan benytte forskellige kontrolstrukturer.
7. Eleven kan erklære og bruge variable samt konstanter.
8. Eleven kan redegøre for brugen af kodekommentar.
9. Eleven kan versionsstyre sit arbejde.
10. Eleven kan benytte et debugging værktøj.
11. Eleven kan vælge hensigtsmæssige datatyper til variable og metoder.
12. Eleven kan erklære og oprette metoder i et objekt med og uden returværdi og parametre, samt gøre brug af disse.

# Overblik
```cs
using System;
namespace ConsoleApp {
    class Program {
        static void Main(string[] args) {
            Console.WriteLine("Hello world!);
        }
    }
}
```

## Typer
```cs
using System;

// Organisering af typer med namespace
// namespace [Name] { [Types]... }
namespace TestClassLibrary {

    // Class (Reference type)
    // [access modifier] [[static]] class [Name] { [members]... }
    public static class ClassName { }

    // Struct (Value type)
    // [access modifier] struct [Name] { [members]... }
    internal struct StructName { }

    // Enum (Value type)
    // [access modifier] enum [Name] { [Values,]... }
    internal enum EnumName {
        First,
        Second,
        Third,
    }
}
```
## Medlemmer
```cs
// Metoder
// [access modifier] [[static]] [return type] [Name] ([parameters..]) { [body] }

public void AddTwoToField() {
    _field += 2;
}

public static int AddNumbers(int x, int y) {
    int result = x + y;
    return result;
}
```