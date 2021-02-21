### Mission information

****

```cs
protected string MissionName {get;}
```

Declaring method: `Start`

This property holds the currently running mission's name.

****

```cs
protected string MissionID {get;}
```

Declaring method: `Start`

This property holds the currently running mission's ID.

****

```cs
protected object MissionObject {get;}
```

Declaring method: `Start`

This property holds the current `Mission` object of the game.

This object corresponds to `SceneManager.Instance.GameplayState.Mission` in the game's internal code.

****

```cs
protected List<string> GetUnsolvedModuleNames();
```

Declaring method: `Start`

Returns a list of unsolved module names.

**ModuleException**: There is no `KMBombInfo` component attached.

****

```cs
protected List<string> GetUnsolvedModuleIDs();
```

Declaring method: `Start`

Returns a list of unsolved module IDs.

**ModuleException**: There is no `KMBombInfo` component attached.