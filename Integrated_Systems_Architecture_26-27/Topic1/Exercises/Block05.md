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
beq  t0, t1, 32
bne  t0, t1, 32
blt  t0, t1, 32
bge  t0, t1, 32
bltu t0, t1, 32
bgeu t0, t1, 32
```

Assume that, in each case, the initial value of the PC is `0x1000`. The immediate operand represents a PC-relative displacement in bytes.

1. Determine whether each branch is taken or not taken.
2. Determine the value of the PC after executing each instruction.
3. Would the results of `beq` and `bne` depend on whether the source operands are interpreted as signed or unsigned integers?
4. Write a RISC-V instruction that branches 32 bytes forward if `t0` is strictly greater than `t1`, using a signed comparison.

<details>
<summary>Show solution</summary>

The register contents can be interpreted as signed or unsigned integers:

| Register | Signed interpretation | Unsigned interpretation |
| --- | --- | --- |
| `t0` | -2 | 4294967294 |
| `t1` | 3 | 3 |

When the branch is taken, the next PC is:

`PC + 32 = 0x1000 + 0x20 = 0x1020`

When the branch is not taken, the next PC is:

`PC + 4 = 0x1004`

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

RISC-V does not provide a native branch-if-greater-than instruction. The same operation can be implemented by reversing the source operands of `blt`:

```asm
blt t1, t0, 32
```

The condition `t1 < t0` is equivalent to `t0 > t1`.

</details>

---

## Exercise 5.2: Tracking the Execution of Branch Instructions

Consider the following RISC-V assembly code, with the memory address of each instruction indicated in a comment:

```asm
bne t0, t1, 8       # 0x1000
add t0, t0, t1      # 0x1004
sub t1, t1, t0      # 0x1008
bne t0, t1, -12     # 0x100C
```

Initially, `t0 = 1`, `t1 = 3` and `PC = 0x1000`.

Stop the execution when the PC reaches address `0x1010`.

1. Calculate the target address of each `bne` instruction.
2. Execute the program manually, showing the evolution of the PC and registers `t0` and `t1`.
3. How many times is the `sub` instruction executed?
4. Is the `add` instruction ever executed?
5. How many instructions are executed in total?

<details>
<summary>Show solution</summary>

The target addresses of the branch instructions are calculated by adding the immediate displacement to the address of the branch instruction itself.

| Branch instruction address | Displacement | Target address |
| --- | --- | --- |
| `0x1000` | +8 bytes | `0x1000 + 8 = 0x1008` |
| `0x100C` | -12 bytes | `0x100C - 0xC = 0x1000` |

The execution proceeds as follows:

| Step | PC before execution | Instruction | `t0` after | `t1` after | Next PC |
| --- | --- | --- | --- | --- | --- |
| 1 | `0x1000` | `bne t0, t1, 8` | 1 | 3 | `0x1008` |
| 2 | `0x1008` | `sub t1, t1, t0` | 1 | 2 | `0x100C` |
| 3 | `0x100C` | `bne t0, t1, -12` | 1 | 2 | `0x1000` |
| 4 | `0x1000` | `bne t0, t1, 8` | 1 | 2 | `0x1008` |
| 5 | `0x1008` | `sub t1, t1, t0` | 1 | 1 | `0x100C` |
| 6 | `0x100C` | `bne t0, t1, -12` | 1 | 1 | `0x1010` |

The final results are:

- `t0 = 1`
- `t1 = 1`
- `PC = 0x1010`
- The `sub` instruction is executed twice.
- The `add` instruction is never executed, since the first branch is taken on both iterations.
- A total of six instructions are executed.

The first `bne` instruction implements a forward conditional branch, whereas the second one implements a backward conditional branch.

Although the code contains only four instructions, some of them are executed multiple times and one of them is never executed.

This illustrates the difference between:

- **Static instruction count:** the number of instructions present in the program (4).
- **Dynamic instruction count:** the number of instructions actually executed (6).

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

jal  ra, 12         # 0x2000
sw   a0, 0(t0)      # 0x2004
jal  zero, 20       # 0x2008

# FUNCTION

add  a0, a0, a1     # 0x200C
bge  a0, zero, 8    # 0x2010
sub  a0, zero, a0   # 0x2014
jalr zero, 0(ra)    # 0x2018
```

Starting with `PC = 0x2000`, execute the code manually until the PC reaches address `0x201C`.

1. Calculate the target addresses of the two `jal` instructions and the `bge` instruction.
2. Show the evolution of the PC and registers `a0` and `ra`.
3. What value is finally stored at memory address `0x3000`?
4. Explain how the `jal` and `jalr` instructions implement the function call and return.
5. Why is `zero` used as the destination register in the second `jal` instruction and in the `jalr` instruction?
6. Which instruction would not be executed if the initial values were `a0 = 10` and `a1 = 5`?

<details>
<summary>Show solution</summary>

### Target addresses

Both `jal` and conditional branch instructions use PC-relative addressing.

| Instruction | Instruction address | Displacement | Target address |
| --- | --- | --- | --- |
| `jal ra, 12` | `0x2000` | +12 bytes | `0x200C` |
| `jal zero, 20` | `0x2008` | +20 bytes | `0x201C` |
| `bge a0, zero, 8` | `0x2010` | +8 bytes | `0x2018` |

### Execution of the program

| Step | PC before execution | Instruction | `a0` after | `ra` after | Next PC |
| --- | --- | --- | --- | --- | --- |
| 1 | `0x2000` | `jal ra, 12` | -10 | `0x2004` | `0x200C` |
| 2 | `0x200C` | `add a0, a0, a1` | -5 | `0x2004` | `0x2010` |
| 3 | `0x2010` | `bge a0, zero, 8` | -5 | `0x2004` | `0x2014` |
| 4 | `0x2014` | `sub a0, zero, a0` | 5 | `0x2004` | `0x2018` |
| 5 | `0x2018` | `jalr zero, 0(ra)` | 5 | `0x2004` | `0x2004` |
| 6 | `0x2004` | `sw a0, 0(t0)` | 5 | `0x2004` | `0x2008` |
| 7 | `0x2008` | `jal zero, 20` | 5 | `0x2004` | `0x201C` |

The value stored at memory address `0x3000` is:

`0x00000005`

The function implements the following operation:

```c
abs(-10 + 5)
```

### Function call

```asm
jal ra, 12
```

The `jal` instruction performs two operations:

- Stores the return address: `ra = PC + 4 = 0x2004`.
- Updates the PC: `PC = PC + 12 = 0x200C`.

Register `ra` therefore contains the address of the instruction that must be executed after returning from the function.

### Function return

```asm
jalr zero, 0(ra)
```

Unlike `jal`, which uses PC-relative addressing, `jalr` calculates the jump target by adding an immediate displacement to the contents of a source register and clearing the least significant bit of the result.

In this example, the target address is:

`PC = (ra + 0) & 0xFFFFFFFE = 0x2004`

Therefore, execution returns to the instruction immediately following the function call.

### Using `zero` as the destination register

Both `jal` and `jalr` write `PC + 4`, calculated from the address of the jump instruction, into their destination register.

However, when `zero` (`x0`) is used as the destination register, this value is discarded.

This allows us to implement:

- An unconditional PC-relative jump using `jal zero, 20`.
- A function return using `jalr zero, 0(ra)`.

In neither case do we need to save a new return address.

Note that the unconditional jump at address `0x2008` prevents the function from being executed again after returning to the main program.

### Alternative input values

If `a0 = 10` and `a1 = 5`, the addition produces 15.

The following branch is taken because 15 is greater than or equal to zero:

```asm
bge a0, zero, 8
```

The PC is updated from `0x2010` to `0x2018`.

Therefore, the following instruction is skipped:

```asm
sub a0, zero, a0
```

The final value stored in memory would be 15 (`0x0000000F`).

</details>

---

[Previous Block](Block04.md) | [Back to Exercise Index](README.md) | [Next Block](Block07.md)
