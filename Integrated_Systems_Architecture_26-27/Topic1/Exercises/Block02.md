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

## Exercise 2.2: Multiplication Instructions

Consider the following initial register values in an RV32IM processor:

| Register | Value |
| --- | --- |
| `t0` | `0xFFFFFFFE` |
| `t1` | `0x00000003` |

Determine the value written into each destination register after executing the following sequence of instructions, both in decimal (signed interpretation) and hexadecimal:

```asm
mul t2, t0, t1
mul t3, t0, t0
mul t4, t2, t3
```

How many bits of the full multiplication result are stored in the destination register?

<details>
<summary>Show solution</summary>

Register `t0` represents -2 and register `t1` represents 3 when interpreted as signed integers.

| Destination register | Operation | Decimal result | Hexadecimal result |
| --- | --- | --- | --- |
| `t2` | -2 × 3 | -6 | `0xFFFFFFFA` |
| `t3` | -2 × (-2) | 4 | `0x00000004` |
| `t4` | -6 × 4 | -24 | `0xFFFFFFE8` |

Although multiplying two 32-bit operands produces a 64-bit result, the `mul` instruction stores only the least significant 32 bits in the destination register.

</details>

---

## Exercise 2.3: Division and Remainder Instructions

Consider the following initial register values in an RV32IM processor:

| Register | Value |
| --- | --- |
| `t0` | `0xFFFFFFF9` |
| `t1` | `0x00000004` |

Determine the value written into each destination register, both in decimal (signed interpretation) and hexadecimal:

```asm
div t2, t0, t1
rem t3, t0, t1
div t4, t1, t0
rem t5, t1, t0
```

<details>
<summary>Show solution</summary>

Register `t0` represents -7 and register `t1` represents 4 when interpreted as signed integers.

| Instruction | Operation | Decimal result | Hexadecimal result |
| --- | --- | --- | --- |
| `div` | -7 / 4 | -1 | `0xFFFFFFFF` |
| `rem` | -7 % 4 | -3 | `0xFFFFFFFD` |
| `div` | 4 / (-7) | 0 | `0x00000000` |
| `rem` | 4 % (-7) | 4 | `0x00000004` |

Signed integer division truncates the quotient towards zero.

In both cases, the following relationship holds:

Dividend = Quotient × Divisor + Remainder

- -7 = (-1) × 4 + (-3).
- 4 = 0 × (-7) + 4.

</details>

---

[Previous Block](Block01.md) | [Back to Exercise Index](README.md) | [Next Block](Block03.md)
