# Block 1: RISC-V Architecture, Memory Model, Registers and Addressing Modes

**Theory slides:** 1-9

**Estimated time:** 10 minutes

[Back to Exercise Index](README.md)

---

## Exercise 1.1: Data Representation

Consider the 8-bit value `0xF8`.

1. What is its decimal value when interpreted as an unsigned integer?
2. What is its decimal value when interpreted as a signed integer in two's complement?
3. What is the resulting 32-bit hexadecimal value after zero extension?
4. What is the resulting 32-bit hexadecimal value after sign extension?

<details>
<summary>Show solution</summary>

The binary representation of `0xF8` is `11111000`.

| Operation | Result |
| --- | --- |
| Unsigned interpretation | 248 |
| Signed interpretation | 248 - 256 = -8 |
| Zero extension | `0x000000F8` |
| Sign extension | `0xFFFFFFF8` |

Zero extension fills the upper bits with zeros, whereas sign extension replicates the most significant bit.

</details>

---

## Exercise 1.2: Memory Model and Alignment

The following data items are stored consecutively in memory, starting at address `0x1000`. Each item must be naturally aligned, leaving only the necessary padding bytes.

| Data item | Size | Value |
| --- | --- | --- |
| A | Byte | `0x25` |
| B | Word | `0x12345678` |
| C | Halfword | `0xABCD` |

1. Determine the starting address of each data item.
2. Show the contents of memory using little-endian byte ordering.
3. How many bytes are left unused between the data items due to alignment?

<details>
<summary>Show solution</summary>

The starting addresses are:

- A: `0x1000`
- B: `0x1004` (multiple of 4).
- C: `0x1008` (multiple of 2).

| Address | Contents |
| --- | --- |
| `0x1000` | `0x25` |
| `0x1001` | Unused |
| `0x1002` | Unused |
| `0x1003` | Unused |
| `0x1004` | `0x78` |
| `0x1005` | `0x56` |
| `0x1006` | `0x34` |
| `0x1007` | `0x12` |
| `0x1008` | `0xCD` |
| `0x1009` | `0xAB` |

Three bytes are left unused due to alignment.

In a little-endian system, the least significant byte of a word or halfword is stored at the lowest address.

</details>

---

## Exercise 1.3: Registers and Addressing Modes

Consider the following register values:

| Register | Value |
| --- | --- |
| `t0` | `0x1000` |
| `t1` | `20` (decimal) |
| `PC` | `0x2000` |

Determine the operand value or effective address in each of the following independent cases:

1. Immediate addressing with an immediate value of 10.
2. Register direct addressing using `t1`.
3. Base-register relative addressing using `t0` and a displacement of +8 bytes.
4. PC-relative addressing with a displacement of -4 bytes.

Additionally, answer the following questions:

5. What happens if an instruction attempts to write a value into register `x0`?
6. What is the value of the PC after executing three consecutive 32-bit instructions that do not modify the normal control flow?

<details>
<summary>Show solution</summary>

| Case | Value or address |
| --- | --- |
| 1. Immediate | 10 |
| 2. Register direct | 20 |
| 3. Base-register relative | `0x1000 + 8 = 0x1008` |
| 4. PC-relative | `0x2000 - 4 = 0x1FFC` |

5. Register `x0` (also known as `zero`) always contains zero. Writing to it has no effect.

6. The PC evolves as follows:

| State | PC |
| --- | --- |
| Initial value | `0x2000` |
| After instruction 1 | `0x2004` |
| After instruction 2 | `0x2008` |
| After instruction 3 | `0x200C` |

Each RV32I instruction occupies 4 bytes.

</details>

---

[Back to Exercise Index](README.md) | [Next Block](Block02.md)
