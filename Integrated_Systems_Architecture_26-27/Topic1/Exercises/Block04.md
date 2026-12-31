# Block 4: Data Transfer Instructions

**Theory slides:** 15

**Estimated time:** 10 minutes

[Back to Exercise Index](README.md)

---

## Exercise 4.1: Loading and Storing Words

Consider two 32-bit integer variables, `x` and `y`, stored in memory:

| Variable | Address | Initial value (decimal) |
| --- | --- | --- |
| `x` | `0x1000` | 10 |
| `y` | `0x1004` | 5 |

Register `t0` initially contains `0x1000`.

Execute the following instructions manually:

```asm
lw  t1, 0(t0)
lw  t2, 4(t0)
add t2, t1, t2
sw  t2, 4(t0)
```

1. Indicate the effective address of each memory access.
2. Determine how the registers and memory contents evolve during execution.
3. Show the final contents of memory in hexadecimal, using little-endian byte ordering.
4. Express the operation performed by this code as a single C statement.

<details>
<summary>Show solution</summary>

The execution proceeds as follows:

| Instruction | Effective address | Result |
| --- | --- | --- |
| `lw t1, 0(t0)` | `0x1000` | `t1 = 10` |
| `lw t2, 4(t0)` | `0x1004` | `t2 = 5` |
| `add t2, t1, t2` | No memory access | `t2 = 15` |
| `sw t2, 4(t0)` | `0x1004` | `y = 15` |

The initial and final contents of memory are:

| Address | Initial contents | Final contents |
| --- | --- | --- |
| `0x1000` | `0x0A` | `0x0A` |
| `0x1001` | `0x00` | `0x00` |
| `0x1002` | `0x00` | `0x00` |
| `0x1003` | `0x00` | `0x00` |
| `0x1004` | `0x05` | `0x0F` |
| `0x1005` | `0x00` | `0x00` |
| `0x1006` | `0x00` | `0x00` |
| `0x1007` | `0x00` | `0x00` |

The equivalent C statement is:

```c
y = x + y;
```

Note that:

- Load instructions copy data from memory to a register.
- Store instructions copy data from a register to memory.
- Arithmetic instructions operate on registers, not directly on memory.
- Register `t0` remains unchanged throughout the execution.

</details>

---

## Exercise 4.2: Loading Bytes and Halfwords

Consider the following initial contents of memory in a little-endian RV32I system:

| Address | Contents |
| --- | --- |
| `0x2000` | `0x34` |
| `0x2001` | `0x80` |
| `0x2002` | `0xFE` |
| `0x2003` | `0xFF` |

Register `t0` initially contains `0x2000`.

Execute the following instructions manually, indicating the 32-bit hexadecimal value written into each destination register:

```asm
lw  t1, 0(t0)
lb  t2, 1(t0)
lbu t3, 1(t0)
lh  t4, 2(t0)
lhu t5, 2(t0)
```

Additionally, answer the following questions:

1. Why do `lb` and `lbu` produce different results even though they access the same memory address?
2. Why do `lh` and `lhu` produce different results?
3. Which of the following instructions would perform a misaligned memory access?

```asm
lw t1, 2(t0)
lh t2, 1(t0)
lb t3, 3(t0)
```

<details>
<summary>Show solution</summary>

The results are:

| Instruction | Data read from memory | Value written into the register |
| --- | --- | --- |
| `lw t1, 0(t0)` | `0xFFFE8034` | `0xFFFE8034` |
| `lb t2, 1(t0)` | `0x80` | `0xFFFFFF80` |
| `lbu t3, 1(t0)` | `0x80` | `0x00000080` |
| `lh t4, 2(t0)` | `0xFFFE` | `0xFFFFFFFE` |
| `lhu t5, 2(t0)` | `0xFFFE` | `0x0000FFFE` |

The differences are due to how the loaded data is extended to 32 bits:

- `lb` reads an 8-bit value and sign-extends it to 32 bits.
- `lbu` reads an 8-bit value and zero-extends it to 32 bits.
- `lh` reads a 16-bit value and sign-extends it to 32 bits.
- `lhu` reads a 16-bit value and zero-extends it to 32 bits.
- `lw` reads a complete 32-bit word, so no extension is necessary.

For example, the byte `0x80` represents -128 when interpreted as a signed 8-bit integer, but 128 when interpreted as an unsigned 8-bit integer.

The memory alignment analysis is:

| Instruction | Effective address | Naturally aligned? |
| --- | --- | --- |
| `lw t1, 2(t0)` | `0x2002` | No: a word requires a multiple of 4 |
| `lh t2, 1(t0)` | `0x2001` | No: a halfword requires a multiple of 2 |
| `lb t3, 3(t0)` | `0x2003` | Yes: a byte can be located at any address |

The first two instructions perform misaligned memory accesses.

</details>

---

## Exercise 4.3: Storing Bytes and Halfwords

Consider the following initial register values:

| Register | Value |
| --- | --- |
| `t0` | `0x3000` |
| `t1` | `0xA1B2C3D4` |

Initially, memory contains the 32-bit word `0x11223344` at address `0x3000`.

Execute the following instructions sequentially:

```asm
sb t1, 1(t0)
sh t1, 2(t0)
lw t2, 0(t0)
```

1. Show the initial contents of memory using little-endian byte ordering.
2. Show how the contents of memory change after each store instruction.
3. Determine the final hexadecimal value of `t2`.
4. Does either store instruction modify the contents of `t1`?

<details>
<summary>Show solution</summary>

The initial word `0x11223344` is stored in memory in little-endian order.

The evolution of memory is:

| Address | Initial contents | After `sb` | After `sh` |
| --- | --- | --- | --- |
| `0x3000` | `0x44` | `0x44` | `0x44` |
| `0x3001` | `0x33` | `0xD4` | `0xD4` |
| `0x3002` | `0x22` | `0x22` | `0xD4` |
| `0x3003` | `0x11` | `0x11` | `0xC3` |

### First instruction

```asm
sb t1, 1(t0)
```

The effective address is `0x3001`.

The `sb` instruction stores only the eight least significant bits of `t1`, which are `0xD4`.

The resulting word in memory is `0x1122D444`.

### Second instruction

```asm
sh t1, 2(t0)
```

The effective address is `0x3002`.

The `sh` instruction stores only the 16 least significant bits of `t1`, which are `0xC3D4`.

Using little-endian byte ordering:

- `0xD4` is stored at address `0x3002`.
- `0xC3` is stored at address `0x3003`.

The resulting word in memory is `0xC3D4D444`.

### Third instruction

```asm
lw t2, 0(t0)
```

The complete word is loaded from memory:

`t2 = 0xC3D4D444`

Register `t1` remains unchanged throughout the execution:

`t1 = 0xA1B2C3D4`

Note that store instructions do not modify their source registers or any memory bytes outside the specified access.

</details>

---

[Previous Block](Block03.md) | [Back to Exercise Index](README.md) | [Next Block](Block05.md)
