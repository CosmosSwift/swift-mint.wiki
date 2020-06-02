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

### `total`

``` swift
let total: Int
```

### `index`

``` swift
let index: Int
```

### `leafHash`

``` swift
let leafHash: Hash
```

### `aunts`

``` swift
let aunts: [Hash]
```

### `description`

``` swift
var description: String
```

## Methods

### `verify(_:_:)`

``` swift
func verify(_ rootHash: Hash, _ leaf: Data) throws
```

### `computeRootHash()`

``` swift
func computeRootHash() throws -> Hash
```
