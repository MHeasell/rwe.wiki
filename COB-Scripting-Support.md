## Legend

| Symbol | Meaning |
| ------ | ------- |
| :heavy_check_mark: | Supported |
| :wrench: | Partially Supported |
| :x: | Not Supported |
| :man_shrugging: | Irrelevant |

## OpCode Support

| Name | Hex Code | Status |
| ---- | -------- | -------|
| MOVE | 0x10001000 | :heavy_check_mark: |
| TURN | 0x10002000 | :heavy_check_mark: |
| SPIN | 0x10003000 | :heavy_check_mark: |
| STOP_SPIN | 0x10004000 | :heavy_check_mark: |
| SHOW | 0x10005000 | :heavy_check_mark: |
| HIDE | 0x10006000 | :heavy_check_mark: |
| CACHE | 0x10007000 | :x: |
| DONT_CACHE | 0x10008000 | :x: |
| MOVE_NOW | 0x1000B000 | :heavy_check_mark: |
| TURN_NOW | 0x1000C000 | :heavy_check_mark: |
| SHADE | 0x1000D000 | :heavy_check_mark: |
| DONT_SHADE | 0x1000E000 | :heavy_check_mark: |
| EMIT_SFX | 0x1000F000 | :wrench: |
| WAIT_FOR_TURN | 0x10011000 | :heavy_check_mark: |
| WAIT_FOR_MOVE | 0x10012000 | :heavy_check_mark: |
| SLEEP | 0x10013000 | :heavy_check_mark: |
| PUSH_CONSTANT | 0x10021001 | :heavy_check_mark: |
| PUSH_LOCAL_VAR | 0x10021002 | :heavy_check_mark: |
| PUSH_STATIC | 0x10021004 | :heavy_check_mark: |
| CREATE_LOCAL_VAR | 0x10022000 | :heavy_check_mark: |
| POP_LOCAL_VAR | 0x10023002 | :heavy_check_mark: |
| POP_STATIC | 0x10023004 | :heavy_check_mark: |
| POP_STACK | 0x10024000 | :heavy_check_mark: |
| ADD | 0x10031000 | :heavy_check_mark: |
| SUB | 0x10032000 | :heavy_check_mark: |
| MUL | 0x10033000 | :heavy_check_mark: |
| DIV | 0x10034000 | :heavy_check_mark: |
| BITWISE_AND | 0x10035000 | :heavy_check_mark: |
| BITWISE_OR | 0x10036000 | :heavy_check_mark: |
| BITWISE_XOR | 0x10037000 | :heavy_check_mark: |
| BITWISE_NOT | 0x10038000 | :heavy_check_mark: |
| RAND | 0x10041000 | :heavy_check_mark: |
| GET_VALUE | 0x10042000 | :wrench: |
| GET_VALUE_WITH_ARGS | 0x10043000 | :wrench: |
| SET_VALUE | 0x10082000 | :wrench: |
| SET_LESS | 0x10051000 | :heavy_check_mark: |
| SET_LESS_OR_EQUAL | 0x10052000 | :heavy_check_mark: |
| SET_GREATER | 0x10053000 | :heavy_check_mark: |
| SET_GREATER_OR_EQUAL | 0x10054000 | :heavy_check_mark: |
| SET_EQUAL | 0x10055000 | :heavy_check_mark: |
| SET_NOT_EQUAL | 0x10056000 | :heavy_check_mark: |
| LOGICAL_AND | 0x10057000 | :heavy_check_mark: |
| LOGICAL_OR | 0x10058000 | :heavy_check_mark: |
| LOGICAL_XOR | 0x10059000 | :heavy_check_mark: |
| LOGICAL_NOT | 0x1005A000 | :heavy_check_mark: |
| START_SCRIPT | 0x10061000 | :heavy_check_mark: |
| CALL_SCRIPT | 0x10062000 | :heavy_check_mark: |
| JUMP | 0x10064000 | :heavy_check_mark: |
| RETURN | 0x10065000 | :heavy_check_mark: |
| JUMP_IF_ZERO | 0x10066000 | :heavy_check_mark: |
| SIGNAL | 0x10067000 | :heavy_check_mark: |
| SET_SIGNAL_MASK | 0x10068000 | :heavy_check_mark: |
| EXPLODE | 0x10071000 | :x: |
| ATTACH_UNIT | 0x10083000 | :x: |
| DROP_UNIT | 0x10084000 | :x: |

## Query Support

TODO
