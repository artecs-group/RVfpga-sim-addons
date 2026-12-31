# Block 5: Conditional Branches and Function Calls

**Theory slides:** 16-17

**Estimated time:** 10 minutes

[Back to Exercise Index](README.md)

---

## Exercise 5.1: Conditional Branch Instructions

Consider the following initial register values:

| Register | Hexadecimal value |
| --- | --- |
| `t0` | `0xFFFFFFFE` |
| `t1` | `0x00000003` |

Consider the following instructions independently:

```asm
beq  t0, t1, target
bne  t0, t1, target
blt  t0, t1, target
bge  t0, t1, target
bltu t0, t1, target
bgeu t0, t1, target
```

Assume that, in each case, the branch instruction is located at address `0x1000` and that the label `target` corresponds to address `0x1020`.

1. Determine whether each branch is taken or not taken.
2. Determine the value of the PC after executing each instruction.
3. What is the PC-relative displacement of the branch?
4. Write a RISC-V instruction that branches to `target` if `t0` is strictly greater than `t1`, using a signed comparison.

<details>
<summary>Show solution</summary>

The register contents can be interpreted as signed or unsigned integers:

| Register | Signed interpretation | Unsigned interpretation |
| --- | --- | --- |
| `t0` | -2 | 4294967294 |
| `t1` | 3 | 3 |

The results are:

| Instruction | Condition evaluated | Branch taken? | Next PC |
| --- | --- | --- | --- |
| `beq` | -2 = 3 | No | `0x1004` |
| `bne` | -2 ≠ 3 | Yes | `0x1020` |
| `blt` | -2 < 3 | Yes | `0x1020` |
| `bge` | -2 ≥ 3 | No | `0x1004` |
| `bltu` | 4294967294 < 3 | No | `0x1004` |
| `bgeu` | 4294967294 ≥ 3 | Yes | `0x1020` |

The `beq` and `bne` instructions compare bit patterns for equality or inequality, so signedness does not affect their results.

The `blt` and `bge` instructions perform signed comparisons, whereas `bltu` and `bgeu` perform unsigned comparisons.

The PC-relative displacement is:

`0x1020 - 0x1000 = 0x20 = 32 bytes`

When the branch is taken, the displacement is added to the address of the branch instruction itself. Otherwise, the PC is incremented by 4.

RISC-V does not provide a native branch-if-greater-than instruction. The same operation can be implemented by reversing the source operands of `blt`:

```asm
blt t1, t0, target
```

The condition `t1 < t0` is equivalent to `t0 > t1`.

</details>

---

## Exercise 5.2: Tracking the Execution of Branch Instructions

Consider the following RISC-V assembly code:

```asm
# Address
# 0x1000
loop:
    bne t0, t1, subtract
# 0x1004
    add t0, t0, t1
# 0x1008
subtract:
    sub t1, t1, t0
# 0x100C
    bne t0, t1, loop
# 0x1010
end:
```

Initially, `t0 = 1`, `t1 = 3` and `PC = 0x1000`.

Stop the execution when the PC reaches the label `end`.

1. Execute the program manually, showing the evolution of the PC and registers `t0` and `t1`.
2. Calculate the PC-relative displacement of each `bne` instruction.
3. How many times is the `sub` instruction executed?
4. Is the `add` instruction ever executed?
5. How many instructions are executed in total?

<details>
<summary>Show solution</summary>

The execution proceeds as follows:

| Step | PC before execution | Instruction | `t0` after | `t1` after | Next PC |
| --- | --- | --- | --- | --- | --- |
| 1 | `0x1000` | `bne t0, t1, subtract` | 1 | 3 | `0x1008` |
| 2 | `0x1008` | `sub t1, t1, t0` | 1 | 2 | `0x100C` |
| 3 | `0x100C` | `bne t0, t1, loop` | 1 | 2 | `0x1000` |
| 4 | `0x1000` | `bne t0, t1, subtract` | 1 | 2 | `0x1008` |
| 5 | `0x1008` | `sub t1, t1, t0` | 1 | 1 | `0x100C` |
| 6 | `0x100C` | `bne t0, t1, loop` | 1 | 1 | `0x1010` |

The PC-relative displacements are:

| Branch instruction address | Target address | Displacement |
| --- | --- | --- |
| `0x1000` | `0x1008` | +8 bytes |
| `0x100C` | `0x1000` | -12 bytes |

The final results are:

- `t0 = 1`
- `t1 = 1`
- `PC = 0x1010`
- The `sub` instruction is executed twice.
- The `add` instruction is never executed, since the first branch is taken on both iterations.
- A total of six instructions are executed.

Although the code contains only four instructions, some of them are executed multiple times and one of them is never executed.

This illustrates the difference between the static instruction count (instructions present in the program) and the dynamic instruction count (instructions actually executed).

</details>

---

## Exercise 5.3: Function Calls and Returns

The following RISC-V assembly code calls a function that computes the absolute value of the addition of two integers and stores the result in memory.

Assume the following initial register values:

| Register | Initial value |
| --- | --- |
| `a0` | -10 |
| `a1` | 5 |
| `t0` | `0x3000` |

The code is stored in memory at the following addresses:

```asm
# MAIN PROGRAM

# 0x2000
    jal ra, abs_sum
# 0x2004
    sw a0, 0(t0)
# 0x2008
    jal zero, end

# FUNCTION

# 0x200C
abs_sum:
    add a0, a0, a1
# 0x2010
    bge a0, zero, return
# 0x2014
    sub a0, zero, a0
# 0x2018
return:
    jalr zero, 0(ra)

# 0x201C
end:
```

Starting with `PC = 0x2000`, execute the code manually until the PC reaches the label `end`.

1. Show the evolution of the PC and registers `a0` and `ra`.
2. What value is finally stored at memory address `0x3000`?
3. Explain how the `jal` and `jalr` instructions implement the function call and return.
4. Why is `zero` used as the destination register in the last `jal` and in the `jalr` instruction?
5. Which instruction would not be executed if the initial values were `a0 = 10` and `a1 = 5`?

<details>
<summary>Show solution</summary>

The execution proceeds as follows:

| Step | PC before execution | Instruction | `a0` after | `ra` after | Next PC |
| --- | --- | --- | --- | --- | --- |
| 1 | `0x2000` | `jal ra, abs_sum` | -10 | `0x2004` | `0x200C` |
| 2 | `0x200C` | `add a0, a0, a1` | -5 | `0x2004` | `0x2010` |
| 3 | `0x2010` | `bge a0, zero, return` | -5 | `0x2004` | `0x2014` |
| 4 | `0x2014` | `sub a0, zero, a0` | 5 | `0x2004` | `0x2018` |
| 5 | `0x2018` | `jalr zero, 0(ra)` | 5 | `0x2004` | `0x2004` |
| 6 | `0x2004` | `sw a0, 0(t0)` | 5 | `0x2004` | `0x2008` |
| 7 | `0x2008` | `jal zero, end` | 5 | `0x2004` | `0x201C` |

The value stored at memory address `0x3000` is:

`0x00000005`

The function implements the following operation:

```c
abs(-10 + 5)
```

### Function call

```asm
jal ra, abs_sum
```

The `jal` instruction performs two operations:

- Stores `PC + 4 = 0x2004` in register `ra`.
- Updates the PC with the target address `0x200C`.

Register `ra` therefore contains the address of the instruction that must be executed after returning from the function.

### Function return

```asm
jalr zero, 0(ra)
```

The `jalr` instruction uses the address stored in `ra` as its jump target, returning execution to address `0x2004`.

Unlike `jal`, which uses PC-relative addressing, `jalr` calculates its target using base-register relative addressing and clears the least significant bit of the resulting address.

### Using `zero` as the destination register

Both `jal` and `jalr` normally write `PC + 4` into their destination register.

However, when `zero` (`x0`) is used as the destination register, this value is discarded.

This allows us to implement:

- An unconditional jump using `jal zero, end`.
- A function return using `jalr zero, 0(ra)`.

In neither case do we need to save a new return address.

### Alternative input values

If `a0 = 10` and `a1 = 5`, the addition produces 15.

The `bge` instruction is taken because 15 is greater than or equal to zero.

Therefore, the following instruction is skipped:

```asm
sub a0, zero, a0
```

The final value stored in memory would be 15 (`0x0000000F`).

</details>

---

[Previous Block](Block04.md) | [Back to Exercise Index](README.md) | [Next Block](Block07.md)
