# CoderType

``` swift
public protocol CoderType
```

## Requirements

### encode(\_:​)

``` swift
static func encode(_ data: Data) -> Data
```

### mustMarshalBinaryLengthPrefixed(\_:​)

``` swift
static func mustMarshalBinaryLengthPrefixed<ProofOperator: ProofOperatorProtocol>(_ pop: ProofOperator) -> Data
```
