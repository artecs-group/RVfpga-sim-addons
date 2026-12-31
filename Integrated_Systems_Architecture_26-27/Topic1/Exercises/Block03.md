# Block 3: Logical and Shift Instructions

**Theory slides:** 13-14

**Estimated time:** 10 minutes

[Back to Exercise Index](README.md)

---

## Exercise 3.1: Logical Instructions

Consider that register `t0` initially contains `0x0F500A34`.

Execute the following instructions manually, indicating the hexadecimal value written into each destination register:

```asm
ori  t1, t0, 0x0FF
andi t2, t0, 0x0FF
xori t3, t0, 0x0FF
```

Explain the effect of each instruction on the eight least significant bits and on the remaining 24 bits.

<details>
<summary>Show solution</summary>

The initial value and the sign-extended immediate operand are:

```text
t0:        0x0F500A34
Immediate: 0x000000FF
```

| Instruction | Hexadecimal result |
| --- | --- |
| `ori t1, t0, 0x0FF` | `0x0F500AFF` |
| `andi t2, t0, 0x0FF` | `0x00000034` |
| `xori t3, t0, 0x0FF` | `0x0F500ACB` |

The operations on the eight least significant bits are:

```text
          00110100   (0x34)
          11111111   (0xFF)
          --------
OR:       11111111   (0xFF)
AND:      00110100   (0x34)
XOR:      11001011   (0xCB)
```

Therefore:

- `ori` sets the eight least significant bits to 1, leaving the remaining bits unchanged.
- `andi` preserves the eight least significant bits and clears all the remaining bits.
- `xori` inverts the eight least significant bits, leaving the remaining bits unchanged.

Logical instructions are particularly useful for manipulating individual bits or groups of bits within a register.

</details>

---

## Exercise 3.2: Shift Instructions

Consider that register `t0` initially contains `0x90700A34`.

Execute the following instructions manually, indicating the hexadecimal value written into each destination register:

```asm
slli t1, t0, 7
srli t2, t0, 7
srai t3, t0, 7
```

1. What happens to the bits shifted out of the register?
2. What is the difference between `srli` and `srai`?
3. Would `srli` and `srai` produce the same result if the most significant bit of the source operand were 0?

<details>
<summary>Show solution</summary>

The initial binary representation of `t0` is:

```text
1001 0000 0111 0000 0000 1010 0011 0100
```

The results of the three instructions are:

```text
slli: 0011 1000 0000 0101 0001 1010 0000 0000
srli: 0000 0001 0010 0000 1110 0000 0001 0100
srai: 1111 1111 0010 0000 1110 0000 0001 0100
```

| Instruction | Operation | Hexadecimal result |
| --- | --- | --- |
| `slli t1, t0, 7` | Logical left shift | `0x38051A00` |
| `srli t2, t0, 7` | Logical right shift | `0x0120E014` |
| `srai t3, t0, 7` | Arithmetic right shift | `0xFF20E014` |

The bits shifted out of the register are discarded.

- `slli` introduces zeros from the right.
- `srli` introduces zeros from the left.
- `srai` replicates the original most significant bit (sign bit) from the left.

Since the most significant bit of `t0` is 1, the logical and arithmetic right shifts produce different results.

If the most significant bit were 0, both right shift instructions would introduce zeros from the left and produce the same result.

</details>

---

## Exercise 3.3: Practical Applications of Logical and Shift Instructions

Write a single RISC-V instruction to perform each of the following independent operations on register `t0`, storing the result in `t1`.

Bits are numbered from 0 (least significant bit) to 31 (most significant bit).

1. Set bit 3 to 1, leaving all other bits unchanged.
2. Clear bit 3 to 0, leaving all other bits unchanged.
3. Invert bit 3, leaving all other bits unchanged.
4. Determine whether the integer stored in `t0` is odd (`t1 = 1`) or even (`t1 = 0`).
5. Multiply the value stored in `t0` by 4 using a shift instruction, assuming no overflow.
6. Extract the most significant bit of `t0`, obtaining either 0 or 1 in `t1`.

<details>
<summary>Show solution</summary>

### 1. Set bit 3

```asm
ori t1, t0, 8
```

The mask is `0x00000008`. OR with 1 sets the corresponding bit, while OR with 0 preserves it.

### 2. Clear bit 3

```asm
andi t1, t0, -9
```

The immediate value -9 is sign-extended to `0xFFFFFFF7`, which contains a 0 in bit 3 and a 1 in all other bits.

AND with 0 clears the corresponding bit, while AND with 1 preserves it.

### 3. Invert bit 3

```asm
xori t1, t0, 8
```

XOR with 1 inverts the corresponding bit, while XOR with 0 preserves it.

### 4. Determine whether an integer is odd or even

```asm
andi t1, t0, 1
```

An integer is odd if its least significant bit is 1, and even if it is 0.

### 5. Multiply by 4

```asm
slli t1, t0, 2
```

Shifting a value two positions to the left is equivalent to multiplying it by 2² = 4, provided that no overflow occurs.

This operation is frequently used when calculating the address of an element in an array of 32-bit integers, since each element occupies four bytes.

### 6. Extract the most significant bit

```asm
srli t1, t0, 31
```

The most significant bit is moved to bit 0, and all other bits are filled with zeros.

This operation can be used to determine whether a signed integer is negative (`t1 = 1`) or non-negative (`t1 = 0`).

</details>

---

[Previous Block](Block02.md) | [Back to Exercise Index](README.md) | [Next Block](Block04.md)
