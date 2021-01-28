# SimpleValueOp

``` swift
public struct SimpleValueOp<Hash: HashType, Codec: CoderType>: ProofOperatorProtocol
```

## Inheritance

[`ProofOperatorProtocol`](./ProofOperatorProtocol)

## Properties

### `key`

``` swift
let key: Data
```

### `type`

``` swift
let type: String = "SimpleValueOp"
```

## Methods

### `run(_:)`

``` swift
public func run(_ data: [Data]) throws -> [Data]
```
