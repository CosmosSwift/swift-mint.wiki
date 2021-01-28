# SimpleMap

``` swift
public struct SimpleMap<Hash: HashType, Codec: CoderType>
```

## Initializers

### `init(_:)`

``` swift
public init(_ map: [String: Data])
```

## Methods

### `set(_:_:)`

``` swift
public mutating func set(_ key: String, _ value: Data)
```

### `hash()`

``` swift
public mutating func hash() -> Hash?
```
