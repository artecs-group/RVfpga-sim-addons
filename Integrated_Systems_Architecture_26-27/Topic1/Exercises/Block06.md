# Block 6: Pseudoinstructions

**Theory slides:** 31-40

**Estimated time:** 10-15 minutes

[Back to Exercise Index](README.md)

---

## Exercise 6.1: Arithmetic and Logical Pseudoinstructions

Translate each of the following RISC-V pseudoinstructions into a single equivalent machine instruction:

```asm
mv   t1, t0
neg  t1, t0
not  t1, t0
seqz t1, t0
snez t1, t0
sltz t1, t0
sgtz t1, t0
```

Assuming that `t0` initially contains -5 (`0xFFFFFFFB`), determine the hexadecimal value written into `t1` by each pseudoinstruction.

Why are pseudoinstructions useful? Do they require additional hardware in the processor?

<details>
<summary>Show solution</summary>

| Pseudoinstruction | Equivalent machine instruction | Operation | Result |
| --- | --- | --- | --- |
| `mv t1, t0` | `addi t1, t0, 0` | Copy the value | `0xFFFFFFFB` |
| `neg t1, t0` | `sub t1, zero, t0` | Arithmetic negation | `0x00000005` |
| `not t1, t0` | `xori t1, t0, -1` | Bitwise negation | `0x00000004` |
| `seqz t1, t0` | `sltiu t1, t0, 1` | Set if equal to zero | `0x00000000` |
| `snez t1, t0` | `sltu t1, zero, t0` | Set if not equal to zero | `0x00000001` |
| `sltz t1, t0` | `slt t1, t0, zero` | Set if less than zero | `0x00000001` |
| `sgtz t1, t0` | `slt t1, zero, t0` | Set if greater than zero | `0x00000000` |

Note the difference between arithmetic and bitwise negation:

- `neg` changes -5 into +5.
- `not` inverts all 32 bits, changing `0xFFFFFFFB` into `0x00000004`.

The translation of `seqz` is particularly interesting:

```asm
sltiu t1, t0, 1
```

The only unsigned integer smaller than 1 is 0. Therefore, this instruction writes 1 if and only if `t0` contains zero.

Similarly, the translation of `snez`:

```asm
sltu t1, zero, t0
```

writes 1 for any nonzero bit pattern, since any nonzero unsigned integer is greater than zero.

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
4. Explain the difference between `li t0, V` (assuming V is defined as a numeric constant) and `la t0, V` (where V is a memory label).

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

### Difference between `li` and `la`

- `li` loads a numeric constant into a register.
- `la` loads the address associated with a memory label into a register.

For example, consider the following data declaration:

```asm
.data
V: .word 25
```

The pseudoinstruction:

```asm
la t0, V
```

loads the memory address of `V`, not the value 25.

To obtain the value stored at that address, a load instruction is required:

```asm
la t0, V
lw t1, 0(t0)
```

After executing these instructions:

- `t0` contains the address of `V`.
- `t1` contains 25.

The exact expansion of `la` may depend on the assembler configuration and linking model. In this exercise, we assume the PC-relative expansion described in the theory slides.

</details>

---

## Exercise 6.3: Branch and Jump Pseudoinstructions

The following code is based on Exercise 5.3. It calls a function that computes the absolute value of the addition of two integers and stores the result in memory.

This time, labels are used instead of explicit PC-relative displacements.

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

1. Rewrite the code using pseudoinstructions wherever possible.
2. Translate the following additional pseudoinstructions into equivalent machine instructions:

```asm
bgt  t0, t1, target
ble  t0, t1, target
bnez t0, target
jr   t0
nop
```

3. Does using pseudoinstructions necessarily reduce the number of machine instructions executed?

<details>
<summary>Show solution</summary>

### Rewriting the program using pseudoinstructions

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

| Original machine instruction | Pseudoinstruction |
| --- | --- |
| `jal ra, abs_sum` | `jal abs_sum` |
| `jal zero, end` | `j end` |
| `bge a0, zero, return` | `bgez a0, return` |
| `sub a0, zero, a0` | `neg a0, a0` |
| `jalr zero, 0(ra)` | `ret` |

The pseudoinstruction `call abs_sum` could also be used instead of `jal abs_sum`.

However, unlike the one-operand form of `jal`, `call` can also be used for more distant functions. Depending on the target distance and the assembler/linker behavior, it may be translated into a sequence of two instructions (`auipc` and `jalr`), or into a single `jal` instruction.

### Additional pseudoinstructions

| Pseudoinstruction | Equivalent machine instruction |
| --- | --- |
| `bgt t0, t1, target` | `blt t1, t0, target` |
| `ble t0, t1, target` | `bge t1, t0, target` |
| `bnez t0, target` | `bne t0, zero, target` |
| `jr t0` | `jalr zero, 0(t0)` |
| `nop` | `addi zero, zero, 0` |

Note that `bgt` and `ble` are implemented by reversing the order of the source operands of existing branch instructions.

The `nop` pseudoinstruction has no effect on the general-purpose registers or memory, although the PC advances normally.

### Pseudoinstructions and performance

Using pseudoinstructions does not necessarily reduce the number of machine instructions executed.

In the rewritten program, each pseudoinstruction is translated into a single machine instruction. Therefore, the resulting machine code is equivalent to that of the original program.

Other pseudoinstructions, such as `li` with a large constant or a long-distance `call`, may require multiple machine instructions.

The main purpose of pseudoinstructions is to simplify assembly programming, not necessarily to improve performance.

</details>

---

[Previous Block](Block05.md) | [Back to Exercise Index](README.md) | [Next Block](Block07.md)
