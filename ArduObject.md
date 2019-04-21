## Variable

1. `isEnabled`. `true` or `false`
```
bool isEnabled;
```

## Method

1. Constructor.
```
ArduObject()
```

2. `Update()`. This method will be called once every frame if `isEnabled` is `true`.
```
virtual void Update(ArduEngine &engine)
```