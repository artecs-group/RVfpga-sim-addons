# Block 6: Pseudoinstructions

**Theory slides:** 31-40

**Estimated time:** 10 minutes

[Back to Exercise Index](README.md)

---

## Exercise 6.1: Arithmetic and Logical Pseudoinstructions

Consider the following RISC-V pseudoinstructions:

```asm
mv  t1, t0
neg t2, t0
not t3, t0
```

Assume that `t0` initially contains -5 (`0xFFFFFFFB`).

1. Translate each pseudoinstruction into an equivalent machine instruction.
2. Determine the hexadecimal value written into each destination register.
3. Do pseudoinstructions require additional hardware in the processor?

<details>
<summary>Show solution</summary>

| Pseudoinstruction | Equivalent machine instruction | Operation | Result |
| --- | --- | --- | --- |
| `mv t1, t0` | `addi t1, t0, 0` | Copy the value | `0xFFFFFFFB` |
| `neg t2, t0` | `sub t2, zero, t0` | Arithmetic negation | `0x00000005` |
| `not t3, t0` | `xori t3, t0, -1` | Bitwise negation | `0x00000004` |

Note the difference between arithmetic and bitwise negation:

- `neg` changes -5 into +5.
- `not` inverts all 32 bits.

Pseudoinstructions simplify assembly programming and improve code readability.

They do not require additional hardware because the assembler translates them into one or more instructions that already belong to the instruction set architecture.

</details>

---

## Exercise 6.2: Loading Constants and Memory Addresses

Consider the following independent pseudoinstructions:

```asm
li t0, 10
li t0, -5
li t0, 0x12345678
li t0, 0x12345ABC
la t0, V
```

For the last pseudoinstruction, assume that:

- The initial value of the PC is `0x00001000`.
- The label `V` corresponds to memory address `0x00002ABC`.
- The assembler uses a PC-relative expansion consisting of `auipc` and `addi`.

Answer the following questions:

1. Translate each pseudoinstruction into equivalent RISC-V machine instructions.
2. How many machine instructions are required in each case?
3. Determine the intermediate and final values of `t0` when two instructions are required.
4. What is the difference between the pseudoinstructions `la t0, V` and `lw t0, V`?

<details>
<summary>Show solution</summary>

Recall the operation performed by the following instructions:

- `lui`: places a 20-bit immediate in the upper 20 bits of a register, filling the lower 12 bits with zeros.
- `auipc`: shifts a 20-bit immediate 12 positions to the left and adds the result to the address of the `auipc` instruction.
- `addi`: adds a sign-extended 12-bit immediate to a register.

### 1. Loading a small positive constant

```asm
li t0, 10
```

Translation:

```asm
addi t0, zero, 10
```

Result:

`t0 = 0x0000000A`

Only one instruction is required.

### 2. Loading a small negative constant

```asm
li t0, -5
```

Translation:

```asm
addi t0, zero, -5
```

Result:

`t0 = 0xFFFFFFFB`

Only one instruction is required.

A signed 12-bit immediate can represent integer values from -2048 to 2047.

### 3. Loading a 32-bit constant

```asm
li t0, 0x12345678
```

Translation:

```asm
lui  t0, 0x12345
addi t0, t0, 0x678
```

The evolution of `t0` is:

| Instruction | Value of `t0` |
| --- | --- |
| `lui` | `0x12345000` |
| `addi` | `0x12345678` |

Two instructions are required.

### 4. Loading a 32-bit constant whose lower 12 bits have bit 11 set

```asm
li t0, 0x12345ABC
```

The lower 12 bits are `0xABC`.

Since bit 11 is 1, the immediate is interpreted as a negative value by the `addi` instruction:

`0xABC - 0x1000 = -0x544 = -1348`

Therefore, the upper 20-bit value must be incremented by 1 to compensate for the negative immediate.

The correct translation is:

```asm
lui  t0, 0x12346
addi t0, t0, -1348
```

The evolution of `t0` is:

| Instruction | Value of `t0` |
| --- | --- |
| `lui` | `0x12346000` |
| `addi` | `0x12345ABC` |

Two instructions are required.

### 5. Loading a memory address

```asm
la t0, V
```

The PC-relative displacement is:

`0x00002ABC - 0x00001000 = 0x00001ABC`

As in the previous case, bit 11 of the displacement is 1. Therefore, the upper part must be incremented by 1.

The PC-relative translation is:

```asm
auipc t0, 0x2
addi  t0, t0, -1348
```

The evolution of `t0` is:

| Instruction | Operation | Value of `t0` |
| --- | --- | --- |
| `auipc` | `0x1000 + 0x2000` | `0x00003000` |
| `addi` | `0x3000 - 0x544` | `0x00002ABC` |

Two instructions are required in this expansion.

### Difference between `la` and `lw`

Consider the following data declaration:

```asm
.data
V: .word 25
```

The pseudoinstructions perform different operations:

| Pseudoinstruction | Value loaded into `t0` |
| --- | --- |
| `la t0, V` | Address of `V` (`0x00002ABC`) |
| `lw t0, V` | Value stored at that address (`25`) |

The pseudoinstruction `lw t0, V` is equivalent to the following sequence:

```asm
la t0, V
lw t0, 0(t0)
```

In the assumed PC-relative expansion, the assembler can implement `lw t0, V` using just two machine instructions:

```asm
auipc t0, 0x2
lw    t0, -1348(t0)
```

The exact expansion may depend on the assembler configuration and linking model.

</details>

---

## Exercise 6.3: Branch and Jump Pseudoinstructions

Consider the following code, based on the function studied in Exercise 5.3:

```asm
main:
    jal  ra, abs_sum
    sw   a0, 0(t0)
    jal  zero, end

abs_sum:
    add  a0, a0, a1
    bge  a0, zero, return
    sub  a0, zero, a0

return:
    jalr zero, 0(ra)

end:
    jal  zero, end
```

Rewrite the code using pseudoinstructions wherever possible.

<details>
<summary>Show solution</summary>

```asm
main:
    jal  abs_sum
    sw   a0, 0(t0)
    j    end

abs_sum:
    add  a0, a0, a1
    bgez a0, return
    neg  a0, a0

return:
    ret

end:
    j    end
```

The following pseudoinstructions have been used:

| Original instruction | Pseudoinstruction |
| --- | --- |
| `jal ra, abs_sum` | `jal abs_sum` |
| `jal zero, end` | `j end` |
| `bge a0, zero, return` | `bgez a0, return` |
| `sub a0, zero, a0` | `neg a0, a0` |
| `jalr zero, 0(ra)` | `ret` |

The pseudoinstruction `call abs_sum` could also be used instead of `jal abs_sum`.

In this example, the pseudoinstructions make the program easier to read without changing its behavior.

</details>

---

[Previous Block](Block05.md) | [Back to Exercise Index](README.md) | [Next Block](Block07.md)
