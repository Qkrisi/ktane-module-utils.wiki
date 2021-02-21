# ReflectionHelper

This class contains methods that help you find a specific type. (Origin: [Mod Selector](https://github.com/ashbash1987/ktanemod-modselector))

****

```cs
public static Type FindType(string fullName, string assemblyName = null);
```

Declaring type: `-`

Gets the type with the specified name. If a non-null `assemblyName` is given, the type will be searched in the given assembly.

****

```cs
public static IEnumerable<Type> GetSafeTypes(this Assembly assembly);
```

Declaring type: `-`

(`System.Reflection.Assembly` extension)

Gets all the types in the given assembly, handling [ReflectionTypeLoadException](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.reflectiontypeloadexception).

If any other exceptions occur, the returned value will be an empty enumerable.