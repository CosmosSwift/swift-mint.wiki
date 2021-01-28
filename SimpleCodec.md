# SimpleCodec

``` swift
public struct SimpleCodec: CoderType
```

## Inheritance

[`CoderType`](./CoderType)

## Methods

### `encode(_:)`

``` swift
public static func encode(_ data: Data) -> Data
```

### `mustMarshalBinaryLengthPrefixed(_:)`

``` swift
public static func mustMarshalBinaryLengthPrefixed<ProofOperator: ProofOperatorProtocol>(_: ProofOperator) -> Data
```
