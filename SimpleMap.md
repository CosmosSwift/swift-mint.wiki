# SimpleMap

``` swift
public struct SimpleMap<Hash: HashType, Codec: CoderType>
```

## Initializers

### `init(_:)`

``` swift
public init(_ map: [String: Data])
```

## Properties

### `kvs`

``` swift
var kvs: [KVPair]
```

### `sorted`

``` swift
var sorted: Bool
```

## Methods

### `set(_:_:)`

``` swift
public mutating func set(_ key: String, _ value: Data)
```

### `sort()`

``` swift
mutating func sort()
```

### `hash()`

``` swift
public mutating func hash() -> Hash?
```
