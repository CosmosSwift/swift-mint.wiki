# SimpleValueOp

``` swift
public struct SimpleValueOp<Hash: HashType, Codec: CoderType>: ProofOperatorProtocol
```

## Inheritance

[`ProofOperatorProtocol`](/ProofOperatorProtocol)

## Properties

### `key`

``` swift
let key: Data
```

### `proof`

``` swift
let proof: SimpleProof<Hash>
```

### `type`

``` swift
let type: String
```

## Methods

### `run(_:)`

``` swift
public func run(_ data: [Data]) throws -> [Data]
```
