## Operator precedence
This section show differents priorities for plugins and operators. The operators or plugins with the same priority are prioritized from left to right.

The following table is based on [Python operator precedence](https://docs.python.org/3/reference/expressions.html#operator-precedence)


|Priority|Constant|Name|Who uses it|Description|
|---|---|---|---|---|
|0|MAX_PRIORITY|Maximun|Nobody|This priority is not used by any operator or plugin. Use this if you need be the first|
|1|MOD_PRIORITY|Modification|Positive, negative and bitwise not|This is used to "convert" a number before any operation|
|2|POW_PRIORITY|Exponentiation|Exponentiation|This is the highest priority used by any native operators or plugin|
|3|DIV_PRIORITY|Division|Multiplication, Division, Modulus||
|4|ADD_PRIORITY|Addition|Addition and Subtraction||
|5|SHF_PRIORITY|Shifts|Bit shift||
|6|BIT_AND_PRIORITY|Bitwise and|Bitwise and||
|7|BIT_XOR_PRIORITY|Bitwise xor|Bitwise xor||
|8|BIT_OR_PRIORITY|Bitwise or|Bitwise or||
|9|LOWEST_PRIORITY|Lowest|Nobody|If your plugin wants to be the last one, then use this priority|
