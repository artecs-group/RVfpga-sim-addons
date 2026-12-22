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

Determine the value written into the destination register by each of the following instructions. Consider each instruction independently.

```asm
add   t2, t0, t1
sub   t2, t0, t1
addi  t2, t0, -4
slt   t2, t0, t1
sltu  t2, t0, t1
slti  t2, t1, -1
sltiu t2, t1, -1
```

Why does RISC-V not provide a `subi` instruction?

<details>
<summary>Show solution</summary>

Register `t0` represents -5 when interpreted as a signed integer and 4294967291 when interpreted as an unsigned integer.

| Instruction | Explanation | Result |
| --- | --- | --- |
| `add` | -5 + 3 = -2 | `0xFFFFFFFE` |
| `sub` | -5 - 3 = -8 | `0xFFFFFFF8` |
| `addi` | -5 - 4 = -9 | `0xFFFFFFF7` |
| `slt` | -5 < 3 (true) | `0x00000001` |
| `sltu` | 4294967291 < 3 (false) | `0x00000000` |
| `slti` | 3 < -1 (false) | `0x00000000` |
| `sltiu` | 3 < 4294967295 (true) | `0x00000001` |

Note that the immediate operand in `sltiu` is also sign-extended to 32 bits before performing the unsigned comparison.

A `subi` instruction is not necessary because subtracting an immediate value can normally be implemented by adding its opposite using `addi`, provided that the resulting immediate fits in 12 signed bits.

</details>

---

## Exercise 2.2: Multiplication Instructions

Consider the following initial register values in an RV32IM processor:

| Register | Value |
| --- | --- |
| `t0` | `0xFFFFFFFE` |
| `t1` | `0x00000003` |

Determine the value written into each destination register:

```asm
mul    t2, t0, t1
mulh   t3, t0, t1
mulhu  t4, t0, t1
mulhsu t5, t0, t1
mulhsu t6, t1, t0
```

Why is there no separate `mul` instruction for unsigned multiplication?

<details>
<summary>Show solution</summary>

Register `t0` represents -2 when interpreted as a signed integer and 4294967294 when interpreted as an unsigned integer.

The 64-bit multiplication results are:

| Operation | 64-bit result |
| --- | --- |
| Signed × Signed: -2 × 3 | `0xFFFFFFFFFFFFFFFA` |
| Unsigned × Unsigned: 4294967294 × 3 | `0x00000002FFFFFFFA` |
| Signed × Unsigned: -2 × 3 | `0xFFFFFFFFFFFFFFFA` |
| Signed × Unsigned: 3 × 4294967294 | `0x00000002FFFFFFFA` |

Therefore:

| Instruction | Destination register | Result |
| --- | --- | --- |
| `mul` | `t2` | `0xFFFFFFFA` |
| `mulh` | `t3` | `0xFFFFFFFF` |
| `mulhu` | `t4` | `0x00000002` |
| `mulhsu` | `t5` | `0xFFFFFFFF` |
| `mulhsu` | `t6` | `0x00000002` |

The lower 32 bits of the multiplication result are identical regardless of whether the operands are interpreted as signed or unsigned integers. Therefore, a single `mul` instruction is sufficient.

Note that in `mulhsu`, the first source operand is interpreted as signed and the second as unsigned.

</details>

---

## Exercise 2.3: Division and Remainder Instructions

Consider the following initial register values in an RV32IM processor:

| Register | Value |
| --- | --- |
| `t0` | `0xFFFFFFF9` |
| `t1` | `0x00000004` |

Determine the value written into each destination register, both in decimal and hexadecimal:

```asm
div  t2, t0, t1
rem  t3, t0, t1
divu t4, t0, t1
remu t5, t0, t1
```

<details>
<summary>Show solution</summary>

Register `t0` represents -7 when interpreted as a signed integer and 4294967289 when interpreted as an unsigned integer.

| Instruction | Decimal result | Hexadecimal result |
| --- | --- | --- |
| `div` | -1 | `0xFFFFFFFF` |
| `rem` | -3 | `0xFFFFFFFD` |
| `divu` | 1073741822 | `0x3FFFFFFE` |
| `remu` | 1 | `0x00000001` |

Signed integer division truncates the quotient towards zero.

In both cases, the following relationship holds:

Dividend = Quotient × Divisor + Remainder

- Signed: -7 = (-1) × 4 + (-3).
- Unsigned: 4294967289 = 1073741822 × 4 + 1.

</details>

---

[Previous Block](Block01.md) | [Back to Exercise Index](README.md) | [Next Block](Block03.md)
