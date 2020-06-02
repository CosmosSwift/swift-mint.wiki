# SubKey

``` swift
public enum SubKey
```

## Inheritance

`CustomStringConvertible`, `Equatable`

## Initializers

### `init?(_:)`

``` swift
public init?(_ string: String)
```

### `init?(_:)`

``` swift
public init?(_ data: Data)
```

### `init?(hex:)`

``` swift
public init?(hex: String)
```

### `init?(path:)`

``` swift
public init?(path: String)
```

### `init?(_:)`

``` swift
public init?(_ bytes: [UInt8])
```

### `init()`

``` swift
fileprivate init()
```

## Enumeration Cases

### `empty`

``` swift
case empty
```

### `url`

``` swift
case url(: String)
```

### `hex`

``` swift
case hex(: Data)
```

## Properties

### `path`

``` swift
var path: String
```

### `emptyKey`

``` swift
let emptyKey
```

### `description`

``` swift
var description: String
```

## Methods

### `data()`

``` swift
public func data() -> Data
```
