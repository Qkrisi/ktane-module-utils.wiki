### Game information

****

```cs
protected bool TwitchPlaysActive;
```

Will be true if Twitch Plays is active.*

****

```cs
protected bool TimeModeActive;
```

Will be true if the bomb is in Time Mode.*

****

```cs
protected bool ZenModeActive;
```

Will be true if the bomb is in Zen Mode.*

****

```cs
protected bool IsTestHarness {get;}
```

Will be true if the bomb was started in the Unity Editor.

****

```cs
protected bool ColorblindMode {get;}
```

Will be true if colorblind mode is enabled. (Requires `KMColorblindMode`.)

****

*Not recommended to use before `KMBombModule.OnActivate()` or `KMNeedyModule.OnActivate()`. Read more about these fields [here](https://github.com/samfundev/KtaneTwitchPlays/wiki/External-Mod-Module-Support#additional-implementation-tasks).