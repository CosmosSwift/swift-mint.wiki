# SimpleProof

``` swift
public struct SimpleProof<Hash: HashType>: Codable, CustomStringConvertible
```

## Inheritance

`Codable`, `CustomStringConvertible`

## Initializers

### `init(total:index:leafHash:aunts:)`

``` swift
public init(total: Int, index: Int, leafHash: Hash, aunts: [Hash]) throws
```

## Properties

### `description`

``` swift
var description: String
```
