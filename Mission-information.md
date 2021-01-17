### Mission information

****

```cs
protected string MissionName {get;}
```

This property holds the currently running mission's name.

****

```cs
protected string MissionID {get;}
```

This property holds the currently running mission's ID.

****

```cs
protected object MissionObject {get;}
```

This property holds the current `Mission` object of the game.

****

```cs
protected List<string> GetUnsolvedModuleNames();
```

Returns a list of unsolved module names.

**ModuleException**: There is no `KMBombInfo` component attached.

****

```cs
protected List<string> GetUnsolvedModuleIDs();
```

Returns a list of unsolved module IDs.

**ModuleException**: There is no `KMBombInfo` component attached.