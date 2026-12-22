# Block 2: Arithmetic, Multiplication and Division Instructions

**Theory slides:** 10-12

**Estimated time:** 10 minutes

[Back to Exercise Index](README.md)

---

## Exercise 2.1: Arithmetic and Comparison Instructions

Consider the following initial register values in an RV32I processor:

| Register | Value |
| --- | --- |
| `t0` | `0xFFFFFFFB` |
| `t1` | `0x00000003` |

Determine the value written into the destination register by each of the following instructions, both in decimal (signed interpretation) and hexadecimal.

```asm
add  t2, t0, t1
sub  t3, t0, t1
addi t4, t0, -4
slt  t5, t0, t1
slt  t6, t1, t0
```

Why does RISC-V not provide a `subi` instruction?

<details>
<summary>Show solution</summary>

Register `t0` represents -5 and register `t1` represents 3 when interpreted as signed integers.

| Instruction | Explanation | Decimal result | Hexadecimal result |
| --- | --- | --- | --- |
| `add` | -5 + 3 | -2 | `0xFFFFFFFE` |
| `sub` | -5 - 3 | -8 | `0xFFFFFFF8` |
| `addi` | -5 - 4 | -9 | `0xFFFFFFF7` |
| `slt` | -5 < 3 (true) | 1 | `0x00000001` |
| `slt` | 3 < -5 (false) | 0 | `0x00000000` |

The `slt` instruction performs a signed comparison and writes 1 if the first source operand is less than the second, or 0 otherwise.

A `subi` instruction is not necessary because subtracting an immediate value can normally be implemented by adding its opposite using `addi`.

</details>

---

## Exercise 2.2: Multiplication and Division Instructions

Consider the following initial register values in an RV32IM processor:

| Register | Value |
| --- | --- |
| `t0` | `0xFFFFFFF9` |
| `t1` | `0x00000004` |

Determine the value written into each destination register, both in decimal (signed interpretation) and hexadecimal:

```asm
mul t2, t0, t1
div t3, t0, t1
rem t4, t0, t1
```

How many bits of the full multiplication result are stored in the destination register?

<details>
<summary>Show solution</summary>

Register `t0` represents -7 and register `t1` represents 4 when interpreted as signed integers.

| Instruction | Operation | Decimal result | Hexadecimal result |
| --- | --- | --- | --- |
| `mul` | -7 × 4 | -28 | `0xFFFFFFE4` |
| `div` | -7 / 4 | -1 | `0xFFFFFFFF` |
| `rem` | -7 % 4 | -3 | `0xFFFFFFFD` |

Although multiplying two 32-bit operands produces a 64-bit result, the `mul` instruction stores only the least significant 32 bits in the destination register.

Signed integer division truncates the quotient towards zero.

The following relationship holds:

Dividend = Quotient × Divisor + Remainder

-7 = (-1) × 4 + (-3)

</details>

---

[Previous Block](Block01.md) | [Back to Exercise Index](README.md) | [Next Block](Block03.md)
