# Registers
Mab have 3 registers which cannot be used from code:
- codP which points to current instruction
- srcP which points to source value of instruction.
- dstP which points to destination value of instruction.
- pseudo register valP which indicates value of ceil pointed by srcP.

# Byte-Code
Mab uses Instruction Set where every single instruction use only 1-byte.
All instruction can be divided into 4 groups:
- srcP jump: increments source pointer.
- dstP jump: increments destination pointer.
- codP jump: increments instruction pointer.
- valP jump: increments current working value.