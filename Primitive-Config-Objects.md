# Introduction

Primitive Config Objects are config types that represent `JsonPrimitive`s.

# Types

+ `NumberPrimitiveObject` – represents `Number`
> + `Float`
> + `Double`
> + `Integer`
> + `BigDecimal`
> + `Long`
> + `Short`
> + `BigInteger`
> + `Byte`

+ `StringPrimitiveObject` – represents `String`
+ `BooleanPrimitiveObject` – represents `Boolean`

# Additional Note

Primitive object types do not need to declare their type, even in a registry config. This is due to `JsonPrimitive`s being parsed specially.