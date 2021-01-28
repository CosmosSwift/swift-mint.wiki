# TMHashStruct

``` swift
public struct TMHashStruct: HashType
```

## Inheritance

[`HashType`](./HashType)

## Initializers

### `init()`

``` swift
public init()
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

### `hash(data:)`

``` swift
public func hash(data: [UInt8]) -> TMHashStruct
```

### `hash(data:)`

``` swift
public static func hash(data: [UInt8]) -> TMHashStruct
```
