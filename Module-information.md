### Module information

****

```cs
protected int ModuleID {get;}
```

Declaring method: `Awake`

This property holds the ID of the module, most of the time used for logging.

****

```cs
protected int MaxID {get;}
```

Declaring method: `Awake`

This property holds the highest ID of all the modules of the same type.

****

```cs
protected KMBombInfo BombInfo {get;}
````

Declaring method: `Start`

If present, this property will hold the KMBombInfo component of the module.

****

```cs
protected KMBombModule BombModule {get;}
````

Declaring method: `Start`

If present, this property will hold the KMBombModule component of the module.

****

```cs
protected KMNeedyModule NeedyModule {get;}
````

Declaring method: `Start`

If present, this property will hold the KMNeedyModule component of the module.