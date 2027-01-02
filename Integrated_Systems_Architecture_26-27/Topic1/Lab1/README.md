# Lab 1 - RISC-V Architecture and ISA with Ripes

In this lab we review the RISC-V architecture and instruction set architecture (ISA) and complete several exercises. We will use [Ripes](https://github.com/mortbopet/Ripes), a visual computer architecture simulator and assembly code editor for RISC-V. In particular, we will work with:

- The 32-bit RISC-V architecture (RV32).
- The base integer instruction set (RV32I) and the multiplication and division extension (M). The compressed instruction extension (C) will remain disabled throughout this lab.
- Assembly and C source code, disassembled and machine code, the 32 integer registers, and the different memory regions.
- The Single Cycle processor model.

Before starting this lab, make sure that you have completed [Lab 0](../Lab0/README.md).

Follow these steps:

1. Read the [Introduction to Ripes](https://github.com/mortbopet/Ripes/blob/master/docs/introduction.md).
2. [Launch Ripes](#launching-ripes) in the environment prepared in Lab 0.
3. Follow the [Example using Ripes](#example-using-ripes) to become familiar with the simulator and configure it for C programming, if necessary.
4. Complete [Exercises 1–3](#exercise-1). Include your answers in the lab report, recording your observations and results as you work through the exercises.

## Launching Ripes

### Ripes in the virtual machine or native Ubuntu

The Ubuntu 24.04 virtual machine provided in Lab 0 already includes Ripes and the course sources. No additional downloads are required to launch the simulator. If you are using a native Ubuntu installation instead, make sure that you have downloaded and extracted the sources as explained in Lab 0.

Open a terminal and execute:

```bash
cd ~/RVfpgaRipes_Sources/Ripes
./Ripes-v2.2.6-linux-x86_64.AppImage
```

If the AppImage is not executable, grant execution permission and launch it again:

```bash
chmod +x Ripes-v2.2.6-linux-x86_64.AppImage
./Ripes-v2.2.6-linux-x86_64.AppImage
```

The required FUSE compatibility library should already be installed in the provided virtual machine. If Ripes reports a FUSE-related error on a native Ubuntu 24.04 installation, install the compatibility library:

```bash
sudo apt update
sudo apt install libfuse2t64
```

**Important:** Do not install the package named `fuse` on Ubuntu 24.04. It can replace FUSE 3 and remove packages required for the desktop environment. The AppImage only requires the FUSE 2 compatibility library (`libfuse2t64`), which can coexist with FUSE 3.

### Optional: Ripes on Windows or macOS

Ripes also provides native executables for Windows and macOS. If you prefer to use Ripes outside the Ubuntu environment, download the corresponding v2.2.6 executable from the [Ripes releases page](https://github.com/mortbopet/Ripes/releases).

- Windows (x86-64): extract `Ripes-v2.2.6-win-x86_64.zip` and run `Ripes.exe`.
- macOS (x86-64): extract `Ripes-v2.2.6-mac-x86_64.zip` and run the application. You may need to allow execution in System Settings → Privacy & Security.

To complete the C programming part of this lab natively on Windows or macOS, you will also need a compatible RISC-V GCC toolchain for your operating system. The compiler configuration described below uses the Linux toolchain. We recommend using the Ubuntu environment prepared in Lab 0 to ensure that you can reproduce all the exercises.

## Example using Ripes

### Working with assembly programs

1. Familiarize yourself with the Ripes interface:

   - On the left-hand side, you can select the Editor, Processor, Cache, Memory, and I/O windows.
   - The Editor window displays the source code on the left, its assembled or compiled version in the middle, and the registers of the simulated processor on the right.

2. Open the processor selection dialog and select the RV32 Single Cycle processor. Enable the M extension and disable the C extension.

3. The following RISC-V assembly program subtracts 1 from every element of vector `v`. Select assembly as the input type in the Editor window and copy the code into the source code editor. This is the program that we will also use in Exercise 1.

   ```asm
     .global main

     .equ n ,10

     .data
     v: .word 12 ,1 , -2 ,15 , -8 ,4 , -31 ,8 ,8 ,25

     .text
     main:
       li s1 , n
       mv s2 , zero # s2 = i
       for:
         beq s2,s1,fin
         la t1 , v 		# t1= base address of v
         slli t3 ,s2 ,2 	# i*4
         add t2 ,t1 ,t3 	# t2= effective address of v[i]
         lw s3 ,0( t2)
         addi s3 ,s3 ,-1
         sw s3 ,0( t2)
         addi s2 ,s2 ,1 	# i=i+1
         j for
       fin:
       j fin
   ```

4. Examine the simulation controls in the toolbar. Hover over each button to see its function. Reset the simulator, then execute the program one instruction at a time using the step controls. You can also move backwards through the execution using the reverse-step control.

5. Observe the source code, the disassembled code, and the register values:

   - The current instruction is highlighted as the program executes.
   - Register values are updated as you advance through the program.
   - The disassembled code contains actual machine instructions rather than the pseudo-instructions in the source code.

6. Open the Memory window. From the Go to section menu, select `.text` and examine the memory locations containing the instructions. Check that the hexadecimal values correspond to the encoded instructions shown in the Editor window.

7. Switch to the `.data` section. Examine the initial values of the elements of vector `v` and observe how they change as the program executes. You can stop the simulation once the program reaches the final infinite loop.

### Working with C programs

Ripes can also compile and execute C programs using an external RISC-V GCC toolchain. The full instructions are available in the [Ripes C programming documentation](https://github.com/mortbopet/Ripes/blob/master/docs/c_programming.md).

1. Configure the RISC-V compiler, if it is not already configured.

   In the supplied virtual machine, first open Edit → Settings → Compiler in Ripes and check whether the compiler is already configured and recognized. If it is, you can continue directly to step 2.

   If the toolchain is not available in your native Ubuntu installation, download the archive `riscv64-unknown-elf-gcc-8.3.0-2020.04.1-x86_64-linux-ubuntu14.tar.gz` from the [SiFive toolchain release page](https://github.com/sifive/freedom-tools/releases/tag/v2020.04.0-Toolchain.Only). Copy it to `~/RVfpgaRipes_Sources/Ripes/` and extract it there.

   In Edit → Settings → Compiler, use Browse to select the compiler executable. Assuming that the extracted toolchain is located in the Ripes directory, its path in the virtual machine is:

   ```
   /home/rvfpga/RVfpgaRipes_Sources/Ripes/riscv64-unknown-elf-gcc-8.3.0-2020.04.1-x86_64-linux-ubuntu14/bin/riscv64-unknown-elf-gcc
   ```

   On native Ubuntu, adapt the path to your own home directory and the actual location of the extracted toolchain.

2. Set the following arguments in the Compiler tab:

   - Compiler arguments: `-O1`
   - Linker arguments: `-static-libgcc -lm`

3. In the Editor window, select C as the input type and copy the following program, which calculates the factorial of a number.

   ```c
   #include <stdio.h>

   int main(void)
   {
      int i, result, num = 7;

      if (num > 1) {
         result = num;
         for (i = num - 1; i > 1; i--)
            result = result * i;
      }
      else
         result = 1;

      printf("Factorial = %d\n", result);

      return 0;
   }
   ```

4. Compile the program by clicking on the hammer icon. If the compilation succeeds, the disassembled code will appear in the central panel of the Editor window.

5. Run the program using the Fast Execution button. Check that the factorial calculation is displayed in the console.

## Exercise 1
Given the following RISC-V assembly code:

```asm
  .global main

  .equ n ,10

  .data
  v: .word 12 ,1 , -2 ,15 , -8 ,4 , -31 ,8 ,8 ,25

  .text
  main:
    li s1 , n
    mv s2 , zero # s2 = i
    for:
      beq s2,s1,fin
      la t1 , v 		# t1= base address of v
      slli t3 ,s2 ,2 	# i*4
      add t2 ,t1 ,t3 	# t2= effective address of v[i]
      lw s3 ,0( t2)
      addi s3 ,s3 ,-1
      sw s3 ,0( t2)
      addi s2 ,s2 ,1 	# i=i+1
      j for
    fin:
    j fin
```

Run the code in Ripes using the RV32 Single Cycle processor with the M extension enabled and the C extension disabled and answer the following questions.
1. Briefly explain what the code does.
2. Provide examples of the different addressing modes we explained in theory based on the instructions in the program (use examples of instructions, not pseudo-instructions).
3. What instruction does the pseudo-instruction `li s1, n` translate to?
4. What instruction does the pseudo-instruction `mv s2, zero` translate to?
5. To which machine instruction in hexadecimal does the pseudo-instruction `mv s2, zero` translate? Considering the format of RISC-V instructions, explain which fields the machine instruction contains.
6. Identify in the memory viewer, one by one, the instructions that make up the for loop. Check whether they are properly aligned and determine the endianness.
7. Analyze in the memory viewer how the vector changes after each iteration.
8. Modify the code so that it subtracts 1 from the components whose stored value is odd and adds 1 to the components whose stored value is even.

## Exercise 2
Given the following RISC-V assembly code:

```asm
.global main

.equ n ,5

.data
res: .word 0

.text
main:
  li a1 , n
  la s3 , res
  call factorial
  sw a0 ,0( s3 )
  fin:
  j fin

factorial:
  # prologue
  addi sp , sp , -8
  sw s1 ,0( sp )
  sw s2 ,4( sp )
  # body
  li s1 ,1
  mv s2 , a1
  li s3 ,1
  for:
    ble s2 , s3 , fin_for
    mul s1 , s1 , s3
    addi s2 , s2 , -1
    j for
  fin_for:
  mv a0 , s1
  # epilogue
  lw s1 ,0( sp )
  lw s2 ,4( sp )
  addi sp , sp ,8
  jr ra

```

Run the code in Ripes using the RV32 Single Cycle processor with the M extension enabled and the C extension disabled, and answer the following questions.
1. The code contains three errors. Identify and correct them until the program works correctly.
2. Find examples of each of the formats used in RISC-V (R, I, S, B, U, J) and explain these formats in detail based on the examples shown.
3. What values does the stack contain, and what is the value of sp during the execution of the subroutine? Justify your answer.
4. Suppose the processor did not include the M extension (you can research this extension online). Perform the multiplication in the factorial function by calling a new subroutine that calculates the multiplication through successive additions (within a loop, add the multiplicand as many times as indicated by the multiplier).

## Exercise 3
This C program compares two integer vectors, U and V, to determine which one is farther from the origin. Instead of using built-in operators, it implements multiplication and integer square root manually. The program computes the Euclidean distance of each vector (rounded up to an integer) and stores the result of the comparison (1 if U is farther, 0 otherwise) in the global variable mayor_u.

```c
# define N 5
int U [N ] = {5 , 2, -3 , 7 , 6};
int V [N ] = {6 , -1 , 1 , 0 , 3};
char mayor_u ;

void guardar ( char valor , char * ubicacion) {
   * ubicacion = valor ;
}

int mul (int a , int b) {
   int res = 0 , sign = 0;
   if (a < 0) {
     sign = 1;
     a = -a ;
   }
   while (a --) res += b;
   if ( sign )
     return - res ;
   else
     return res ;
}

int i_sqrt (int a) {
   int root = 0;
   while ( mul ( root , root ) < a ) {
     root ++;
   }
   return root ;
}

int eucl_dist (int w [] , int size ) {
   int acc = 0;
   for ( int i = 0; i < size ; i ++) {
     acc += mul (w[ i] , w[ i ]) ;
   }
   return i_sqrt ( acc );
}

void main () {
   int d_u = eucl_dist (U , N );
   int d_v = eucl_dist (V , N );
   char mayor = d_u > d_v ;
   guardar ( mayor , & mayor_u ) ;
}
```

Configure the simulator and compile the program as follows:

1. Select the RV32 Single Cycle processor and disable both the M and C extensions.
2. Select C as the input type in the Editor window.
3. Set the optimization level to `-O1` in Edit → Settings → Compiler. Use the same compiler and linker settings as in the example above.
4. Compile the program by clicking on the hammer icon.

Run the code in Ripes and answer the following questions.
1. Confirm that the final result is correct.
2. The following is an example of the `main` function obtained after compiling the program with the proposed toolchain and settings. The addresses and generated instructions may differ if a different compiler or configuration is used.
    * Explain the two invocations of the `eucl_dist` function from the point of view of the RISC-V Calling Convention (analyze both the input and output parameters).
    * Identify clearly the prologue/epilogue and explain them.

        ```asm
        00010240 <main>:
            10240:        ff010113        addi x2 x2 -16
            10244:        00112623        sw x1 12 x2
            10248:        00812423        sw x8 8 x2
            1024c:        00912223        sw x9 4 x2
            10250:        00011537        lui x10 0x11
            10254:        6c050493        addi x9 x10 1728
            10258:        00500593        addi x11 x0 5
            1025c:        6c050513        addi x10 x10 1728
            10260:        f79ff0ef        jal x1 -136 <eucl_dist>
            10264:        00050413        addi x8 x10 0
            10268:        00500593        addi x11 x0 5
            1026c:        01448513        addi x10 x9 20
            10270:        f69ff0ef        jal x1 -152 <eucl_dist>
            10274:        00852533        slt x10 x10 x8
            10278:        c6a18c23        sb x10 -904 x3
            1027c:        00c12083        lw x1 12 x2
            10280:        00812403        lw x8 8 x2
            10284:        00412483        lw x9 4 x2
            10288:        01010113        addi x2 x2 16
            1028c:        00008067        jalr x0 x1 0
        ```

3. The following is the corresponding example of the `i_sqrt` function obtained after compiling the program.
    * Identify clearly the prologue/epilogue and explain them.
    * Explain each instruction in the body of this function and what it is used for.

        ```asm
        00010190 <i_sqrt>:
            10190:        ff010113        addi x2 x2 -16
            10194:        00112623        sw x1 12 x2
            10198:        00812423        sw x8 8 x2
            1019c:        00912223        sw x9 4 x2
            101a0:        00050493        addi x9 x10 0
            101a4:        00000413        addi x8 x0 0
            101a8:        00040593        addi x11 x8 0
            101ac:        00040513        addi x10 x8 0
            101b0:        f9dff0ef        jal x1 -100 <mul>
            101b4:        00955663        bge x10 x9 12
            101b8:        00140413        addi x8 x8 1
            101bc:        fedff06f        jal x0 -20
            101c0:        00040513        addi x10 x8 0
            101c4:        00c12083        lw x1 12 x2
            101c8:        00812403        lw x8 8 x2
            101cc:        00412483        lw x9 4 x2
            101d0:        01010113        addi x2 x2 16
            101d4:        00008067        jalr x0 x1 0
        ```
