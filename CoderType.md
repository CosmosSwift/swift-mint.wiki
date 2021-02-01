# CoderType

``` swift
public protocol CoderType
```

## Requirements

### encode(\_:​)

``` swift
static func encode(_ object: Data) throws -> Data
```

### mustMarshalBinaryLengthPrefixed(\_:​)

``` swift
static func mustMarshalBinaryLengthPrefixed<ProofOperator: ProofOperatorProtocol>(_ pop: ProofOperator) -> Data
```
