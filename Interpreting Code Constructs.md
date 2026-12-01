# Interpreting Code Constructs

In this section, we’ll examine how common C code structures translate into assembly language. Since a significant amount of malware is written in high-level languages, recognizing these patterns in assembly will be invaluable for understanding malware behavior.

---

## Global and Local Variables

In C language, global and local variables are declared similarly, but their representation in assembly differs significantly due to how they are stored and accessed in memory.

### Local Variable

<img width="979" height="816" alt="image" src="https://github.com/user-attachments/assets/a635da0c-b092-49e9-99fd-209e4f1ef2e5" />

Local Variables are defined within functions and are accessible only within that specific function. In assembly, these variables are stored on the stack, with their addresses relative to the base pointer (EBP register).

In the above example C program, we have two local variables: “attack_count” and “stealth_factor”. When we analyze the disassembled code, comments (highlighted in pink) indicate where these variables are stored in the stack.

The disassembler uses labels such as “var_*” to represent these local variables:

- “var_8h” corresponds to “attack_count”, stored at “stack - 0x8 (ebp - 0x8)”
- “var_ch” corresponds to “stealth_factor”, stored at “stack - 0xC (ebp - 0xC)”

These labels allow reverse engineers to identify and track local variables without needing to recalculate stack offsets repeatedly. Instead of repeatedly calculating memory offsets like “ebp - 0xC”, the disassembler provides a label (like “var_ch”) to represent the memory location, simplifying the analysis process.

The following instructions assign values to these variables in memory:

```asm
mov dword var_8h, 5
mov dword var_ch, 3
```

These instructions are used to assign the values “5” and “3” to the local variables “var_8h” and “var_ch” at their respective memory offsets (“ebp-0x8” and “ebp-0xC”).

### Global Variable

<img width="987" height="771" alt="image" src="https://github.com/user-attachments/assets/278492e8-4204-419e-83ab-1deea5767b25" />

Global Variables are declared outside of functions and can be accessed by any function within the program. In assembly, these variables are stored at fixed memory addresses rather than on the stack, making them accessible throughout the program.

The first instruction “mov edx, dword data.00403004” loads the value stored at memory address “0x403004” into the EDX register. This address corresponds to that global variable.

Similarly, “mov eax, dword data.00403008” loads the value from memory address “0x403008” into the EAX register, representing another global variable.

Unlike local variables, these global variables are accessed directly via their fixed memory addresses (“data.0x403004” and “data.0x403008”) without referencing the stack. This difference highlights that global variables can be modified or read by any function within the program, as they exist outside the scope of individual functions.

---

## Arithmetic Operations

<img width="1105" height="716" alt="image" src="https://github.com/user-attachments/assets/1896e08d-48fd-428b-a16f-719fe962d886" />

In this example, the variables “a” and “b” are local variables that are stored on the stack. The disassembler has labeled these variables as “var_8h” and “var_ch” respectively, where “var_8h” corresponds to “a” and “var_ch” corresponds to “b”.

### Initialization of Variables (1 & 2)

- The value “10” is assigned to “var_8h” (corresponding to “a”).
- The value “20” is assigned to “var_ch” (corresponding to “b”).

The variable “c” (represented as “var_10h”) will be used to store the results of the subsequent arithmetic operations.

### Addition Operation (3)

To perform the addition, the value of “a” (“var_8h”) is moved into the EDX register, while the value of “b” (“var_ch”) is loaded into the EAX register.

The “add” instruction is used to add the contents of EDX (value of “a”) to EAX (value of “b”), storing the result in EAX.

The result of EAX (which is now “a + b”) is then stored in “var_10h”, corresponding to the variable “c” in the C program.

### Division Operation (6)

The value of “b” is loaded into EAX, and the “cdq” instruction is used to extend the sign of EAX into the EDX register. This sets up the “edx:eax” register pair for division, where EDX will hold the high-order 32 bits and EAX will hold the low-order 32 bits of the dividend.

The “idiv” instruction divides “edx:eax” by the value of “a” (from “var_8h”). The quotient of the division is stored in EAX, and the remainder is stored in EDX.

The quotient (result of the division) is then saved into “var_10h” (variable “c”).

### Other Operations (4,5, & 7)

The subtraction (c = a - b), multiplication (c = a * b), and Modulus (c = b % a) operations follow a similar pattern:

- Values of “a” and “b” are loaded into the registers EAX and EDX.
- The corresponding arithmetic instruction (sub, imul, or idiv) is executed.
- The result is then stored in “var_10h” (which corresponds to “c”).

---

## If Statements

<img width="1224" height="805" alt="image" src="https://github.com/user-attachments/assets/651d228c-6807-468c-9b45-b8ea319a81f7" />

This example illustrates how a basic if-else conditional statement from C is translated into assembly instructions.

### 1. Initialization of Variable

The instruction “mov dword var_8h, 1” sets the value of the variable “virtual_machine” to “1”.

Here, “var_8h” is the local stack variable corresponding to “virtual_machine”.

### 2. Decision Maker

The CMP instruction compares the value of “virtual_machine” (which is “1”) with “0”. This corresponds to the “if (virtual_machine == 0)” condition in the above C code.

The comparison instruction is used to set the condition flags, which are then evaluated by a subsequent jump instruction to determine the next execution path based on the comparison result.

JNE stands for Jump if Not Equal. This instruction will jump to the address “0x40155b” if the “virtual_machine” is not equal to 0 (ZF = 0).

In this example, since “virtual_machine” is 1 (not 0), the JNE will jump to address “0x40155b”, bypassing the code block associated with the if statement.

### 3. If True

This block executes “if virtual_machine == 0”, but it’s skipped in this example.

If the condition were true, the following would occur:

- The mov instruction would prepare the string "virtual_machine is 0.\nEncryption begins!" to be printed by pushing it onto the stack (esp).
- The “Call” instruction would invoke printf function to print the prepared string.
- The JMP instruction would skip the “else” block and jump to the end of the function at address “0x401567”.

### 4. Else

If JNE jumped to address “0x40155b” (which it does in this example because the virtual_machine variable is 1):

- It prepares the string "virtual_machine is 1.\nSelf Destruct!" to be printed by pushing it onto the stack.
- Calls the printf function to print the message, "virtual_machine is 1.\nSelf Destruct!".

### Graph View Representation

We can view the same code in Graph view which represents the branching decisions made by the program, making it easier to visualize the conditional paths:

<img width="1827" height="632" alt="image" src="https://github.com/user-attachments/assets/cd04629d-a2aa-4c04-8ac3-610b55607aec" />

In this illustration, the arrows indicate the flow of execution based on different conditions.

- **Green Arrow (True Branch):** Indicates the path taken when JNE evaluates as true, meaning “virtual_machine” is not zero.
- **Red Arrow (False Branch):** Represents the path for the condition “virtual_machine == 0”, which leads to the “if” block.

---

## Loops

<img width="1555" height="400" alt="image" src="https://github.com/user-attachments/assets/d22abba5-9083-4dc6-a52d-36e2c15b1649" />

This example shows how a “for” loop from C translates into assembly code, using comparison and jump instructions to control loop execution.

### Initialization and Condition Check

The initial value of the loop counter (“var_8h”) is set to “1”, matching the initialization statement “int i = 1” in the C code.

The loop counter (“var_8h”) is compared to “5” using the CMP instruction. This corresponds to the “for” loop condition check (“i <= 5”) in C.

If the counter exceeds “5”, the JG (Jump if Greater) instruction breaks the loop by jumping to address “0x401568”, exiting the loop.

### Loop Body

If the condition is met (counter is not greater than 5), the loop body executes. The current value of the counter is printed by calling printf, displaying the counter value.

### Counter Increment and Loop Continuation

After printing, the counter is incremented by “1” using the ADD instruction.

An unconditional JMP instruction then jumps back to the comparison instruction, forming a loop structure.

This loop continues until the counter exceeds “5”, after which the loop exits to address “0x401568”.

### Graph View Representation

<img width="1531" height="827" alt="image" src="https://github.com/user-attachments/assets/ccaa210b-bd00-4aff-be9c-a29b03240b85" />

In the Graph View, the structure of the loop is visually represented:

- **(A):** Indicates the Initialization of the Counter.
- **(B):** Represents the Comparison and Decision-Making Block.
- **(C):** Shows the Loop Body Block where the core operations occur.
- **(D):** Marks the Exit Block, where the loop terminates.

---

## Conclusion

In this section, we analyzed how various code constructs are represented in assembly language, enhancing our understanding of the translation from high-level code. In the next section, we will explore the intricacies of functions in assembly, including different calling conventions and methods for passing arguments, further deepening our understanding of assembly language dynamics.

---

## 🔑 Key Takeaway

Understanding how common C constructs translate into assembly is essential for interpreting compiled malware. Local and global variables have different memory representations, arithmetic operations rely on CPU instructions and registers, and conditional statements and loops use comparisons and jump instructions to control execution flow. Recognizing these patterns helps analysts reconstruct program logic and identify potentially malicious behavior.
