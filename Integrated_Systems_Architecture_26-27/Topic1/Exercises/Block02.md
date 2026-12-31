# Block 2: Arithmetic, Multiplication and Division Instructions

**Theory slides:** 10-12

**Estimated time:** 10-15 minutes

[Back to Exercise Index](README.md)

---

## Exercise 2.1: Basic Arithmetic Instructions

Consider the following RISC-V assembly code:

```asm
addi t0, zero, 2
addi t1, zero, 3
sub  t2, t1, t0
add  t3, t0, t1
addi t4, t3, -8
```

1. Execute the instructions manually, indicating the value written into the destination register by each instruction, both in decimal (signed interpretation) and hexadecimal.
2. Why does RISC-V not provide a `subi` instruction?
3. Write an instruction that subtracts 5 from the current value of `t0` and stores the result in `t0` itself.

<details>
<summary>Show solution</summary>

| Instruction | Operation | Decimal result | Hexadecimal result |
| --- | --- | --- | --- |
| `addi t0, zero, 2` | 0 + 2 | 2 | `0x00000002` |
| `addi t1, zero, 3` | 0 + 3 | 3 | `0x00000003` |
| `sub t2, t1, t0` | 3 - 2 | 1 | `0x00000001` |
| `add t3, t0, t1` | 2 + 3 | 5 | `0x00000005` |
| `addi t4, t3, -8` | 5 - 8 | -3 | `0xFFFFFFFD` |

A `subi` instruction is not necessary because subtracting an immediate value can normally be implemented by adding its opposite using `addi`.

The instruction requested in question 3 is:

```asm
addi t0, t0, -5
```

After executing this instruction, `t0` contains -3 (`0xFFFFFFFD`).

</details>

---

## Exercise 2.2: Signed and Unsigned Comparison Instructions

Consider the following RISC-V assembly code:

```asm
addi t0, zero, -2
addi t1, zero, 3
slt  t2, t0, t1
sltu t3, t0, t1
```

1. What are the hexadecimal values of `t0` and `t1` after executing the first two instructions?
2. What are the values of `t2` and `t3` after executing the last two instructions?
3. Explain why `slt` and `sltu` produce different results even though their source operands contain exactly the same bits.
4. What would be the results of the following instructions?

```asm
slt  t4, t1, t0
sltu t5, t1, t0
```

<details>
<summary>Show solution</summary>

After executing the first two instructions:

| Register | Hexadecimal value | Signed interpretation | Unsigned interpretation |
| --- | --- | --- | --- |
| `t0` | `0xFFFFFFFE` | -2 | 4294967294 |
| `t1` | `0x00000003` | 3 | 3 |

The comparison instructions produce the following results:

| Instruction | Comparison | Result |
| --- | --- | --- |
| `slt t2, t0, t1` | -2 < 3 (true) | `t2 = 1` |
| `sltu t3, t0, t1` | 4294967294 < 3 (false) | `t3 = 0` |
| `slt t4, t1, t0` | 3 < -2 (false) | `t4 = 0` |
| `sltu t5, t1, t0` | 3 < 4294967294 (true) | `t5 = 1` |

The `slt` instruction interprets its operands as signed integers in two's complement, whereas `sltu` interprets them as unsigned integers.

Both instructions write 1 if the comparison is true and 0 otherwise.

The registers themselves do not distinguish between signed and unsigned data. It is the instruction that determines how their contents are interpreted.

</details>

---

## Exercise 2.3: Multiplication and Division Instructions

Consider the following initial register values in an RV32IM processor:

| Register | Value |
| --- | --- |
| `t0` | `0xFFFFFFF9` |
| `t1` | `0x00000004` |

Execute the following instructions manually:

```asm
mul  t2, t0, t1
mulh t3, t0, t1
div  t4, t0, t1
rem  t5, t0, t1
```

1. Determine the hexadecimal value written into each destination register.
2. Which part of the multiplication result is stored by `mul`? And by `mulh`?
3. What are the quotient and remainder of the division in decimal? Verify the relationship between the dividend, divisor, quotient and remainder.

Now consider a second case, in which the source registers contain:

| Register | Value |
| --- | --- |
| `t0` | `0x40000000` |
| `t1` | `0x00000004` |

4. What would be the results of executing the `mul` and `mulh` instructions with these new values?
5. Would the `mul` instruction alone be sufficient to obtain the full multiplication result in this second case?

<details>
<summary>Show solution</summary>

### First case

Register `t0` represents -7 and register `t1` represents 4 when interpreted as signed integers.

The full 64-bit multiplication result is:

`-7 × 4 = -28 = 0xFFFFFFFFFFFFFFE4`

| Instruction | Operation | Hexadecimal result |
| --- | --- | --- |
| `mul t2, t0, t1` | Lower 32 bits of the product | `0xFFFFFFE4` |
| `mulh t3, t0, t1` | Upper 32 bits of the signed product | `0xFFFFFFFF` |
| `div t4, t0, t1` | Signed integer quotient (-1) | `0xFFFFFFFF` |
| `rem t5, t0, t1` | Signed integer remainder (-3) | `0xFFFFFFFD` |

Multiplying two 32-bit operands produces a full result that can require 64 bits.

- `mul` stores the least significant 32 bits of the product.
- `mulh` stores the most significant 32 bits of the signed product.

Signed integer division truncates the quotient towards zero.

The following relationship holds:

Dividend = Quotient × Divisor + Remainder

`-7 = (-1) × 4 + (-3)`

### Second case

The full multiplication result is:

`0x40000000 × 4 = 0x0000000100000000`

| Instruction | Hexadecimal result |
| --- | --- |
| `mul t2, t0, t1` | `0x00000000` |
| `mulh t3, t0, t1` | `0x00000001` |

In this case, the `mul` instruction alone is not sufficient to obtain the full result, since the product cannot be represented using only 32 bits.

Combining the upper 32 bits obtained with `mulh` and the lower 32 bits obtained with `mul` provides the full 64-bit signed multiplication result.

</details>

---

[Previous Block](Block01.md) | [Back to Exercise Index](README.md) | [Next Block](Block03.md)
