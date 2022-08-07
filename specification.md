# Registers
Mab have 3 registers which cannot be used from code:
- `codP` which points to current instruction
- `srcP` which points to current source ceil of instruction.
- `dstP` which points to current destination ceil of instruction.
- Pseudo register `valP` which links current value of ceil pointed by srcP to ceil pointed by dstP.

# Instruction Set
Mab uses byte-code, so every single instruction is represented by a single byte in memory.<br/>
For each register exist same instructions, which by the standard model increment register by `k=1`.<br/>
The model also can be changed by adding these flags to instruction:
- `IF` which negate `k`: `k=k*-1`.
- `EF` which extends `k` with a current value of ceil pointed by `srcP` and decrements `srcP` by `1`.
- `MF` which interrupts execution until mutex will unlocked. This can be used for work with I/O or with other threads.
- `LF` which executes instruction only if `srcP` is lower than `dstP`.
- `EF` which executes instruction only if `srcP` is equal to `dstP`.
- `GF` which executes instruction only if `srcP` is greater than `dstP`.
