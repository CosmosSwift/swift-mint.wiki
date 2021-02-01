# SimpleCodec

``` swift
public struct SimpleCodec: CoderType
```

## Inheritance

[`CoderType`](./CoderType)

## Methods

### `encode(_:)`

``` swift
public static func encode(_ object: Data) throws -> Data
```

### `mustMarshalBinaryLengthPrefixed(_:)`

``` swift
public static func mustMarshalBinaryLengthPrefixed<ProofOperator: ProofOperatorProtocol>(_: ProofOperator) -> Data
```
