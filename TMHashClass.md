# TMHashClass

``` swift
public final class TMHashClass: HashType
```

## Inheritance

[`HashType`](./HashType)

## Initializers

### `init()`

``` swift
public convenience init()
```

### `init(value:)`

``` swift
public init(value: [UInt8])
```

## Properties

### `value`

``` swift
let value: [UInt8]
```

### `size`

``` swift
let size: Int = 32
```

## Methods

### `==(lhs:rhs:)`

``` swift
public static func ==(lhs: TMHashClass, rhs: TMHashClass) -> Bool
```

### `hash(data:)`

``` swift
public func hash(data: [UInt8]) -> TMHashClass
```

### `hash(data:)`

``` swift
public static func hash(data: [UInt8]) -> TMHashClass
```
