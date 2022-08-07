# Registers
Mab have 3 registers which cannot be used from code:
- codP which points to current instruction
- srcP which points to current source ceil of instruction.
- dstP which points to current destination ceil of instruction.
- pseudo register valP which indicates current value of ceil pointed by srcP.

# Byte-Code
Mab uses Instruction Set where every single instruction represented by a single byte.
Exist same number of instruction for each register.
Standart model of instruction is increment register by 1.
