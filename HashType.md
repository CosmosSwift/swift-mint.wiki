# HashType

``` swift
public protocol HashType: Codable, Comparable, CustomStringConvertible
```

## Inheritance

`Codable`, `Comparable`, `CustomStringConvertible`

## Requirements

## value

``` swift
var value: [UInt8]
```

## init(value:)

``` swift
init(value: [UInt8])
```

## size

``` swift
var size: Int
```

## hash(data:)

``` swift
func hash(data: [UInt8]) -> Self
```

## hash(data:)

``` swift
static func hash(data: [UInt8]) -> Self
```
