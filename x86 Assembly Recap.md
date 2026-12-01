# x86 Assembly Recap

## What is Assembly Language?

Assembly language is a low-level programming language used to communicate with a computer’s hardware. Unlike high-level languages such as Python or Java, assembly is much closer to the machine’s native language (binary code). While this makes it highly efficient and powerful, it is also more challenging to read and understand due to its complexity.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/d9674c6f-408e-49ab-8bd9-06816072cb7e" />

Malware is typically written in high-level languages like C or C++, but once compiled, it’s transformed into machine code (a set of binary instructions). These instructions are executed by the CPU. To analyze and understand the actions of malware, analysts often use disassemblers to convert the machine code back into assembly language, making the malware's behavior more interpretable for human analysis.

<img width="1807" height="434" alt="image" src="https://github.com/user-attachments/assets/04fcc1cf-cf5b-4bfd-86ac-4e05bea5059e" />

---

## Key Reasons for Using Assembly in Malware Analysis

### Understanding Low-Level Operations

Assembly language provides insight into how malware interacts with system resources like memory, files, and networks at the machine level. It allows analysts to see precise instruction sequences, function calls, and memory operations that are often hidden or abstracted away in high-level languages. This low-level view is essential for understanding how malware manipulates the system.

### Identifying Malicious Intents

In malware analysis, the source code is almost never available. To uncover the malware's purpose, analysts must reverse engineer the compiled binary code into a readable form, typically Assembly. Tools like Ghidra or Cutter are used to disassemble machine code back into Assembly. By analyzing the Assembly instructions, analysts can understand logic flows, identify functions, and determine the specific tasks the malware is programmed to perform.

### Detecting Obfuscation and Anti-Analysis Techniques

Malware often employs obfuscation and anti-analysis methods such as packing, encryption, and code mutation to make analysis more difficult. These techniques operate at the machine code level, where Assembly knowledge becomes crucial. Analysts skilled in Assembly can spot control flow manipulations, jumps, and patterns of obfuscation, enabling them to bypass these barriers and reveal the malware’s true behavior.

---

## Why don’t we just Decompile the Binary?

- **Loss of High-Level Information:** When source code is compiled into machine code, key details like variable names and function structures are stripped away. Decompilers struggle to recover these, making the resulting code less readable and lacking important context.
- **Obfuscation Techniques:** Malware authors use techniques like encryption, packing, and instruction substitution to hide their code. These distortions can confuse decompilers, while assembly gives a clearer look at what’s really going on under the hood.
- **Compiler Optimizations:** During compilation, optimizations are applied that change the structure of the code, making it harder for decompilers to recreate an accurate high-level version.
- **Anti-Decompilation Techniques:** Many malware samples include techniques specifically designed to break decompilers, such as junk code or complex control flows. These tactics are easier to recognize and bypass when analyzing assembly.
- **Granular Control and Precision:** Assembly offers a detailed view of the malware’s behavior at the instruction level, allowing analysts to trace its execution flow and uncover hidden operations. This level of precision is crucial for fully understanding malicious functionality.

Assembly is the closest approximation to the "source of truth" in reverse engineering, providing essential insights into how malware interacts with hardware and system resources. Understanding assembly is crucial for deep code analysis, reverse engineering, and uncovering the behavior and intent of malware.

---

## Syntax Styles

Assembly language syntax can vary based on the platform, assembler, and CPU architecture. The two most prevalent syntax styles for x86 assembly are “Intel” and “AT&T” syntax. In this module, we'll focus only on Intel syntax to simplify our discussions and to focus on the core concepts of code analysis.

The key takeaway is to prioritize mastering the principles of code analysis itself. While differences between syntax styles and tools exist, they are relatively minor and can be learned as you progress.

---

## Intel Instruction Format

<img width="1095" height="116" alt="image" src="https://github.com/user-attachments/assets/68aa8d78-26be-47e3-a4c3-38dd1f9c9933" />

**Note:** Here, the Square brackets () depict that the component is optional. Mnemonic is the only mandatory component in an assembly instruction.

<img width="1175" height="475" alt="image" src="https://github.com/user-attachments/assets/1ffd1e2d-b206-4648-84de-d8fc927f1484" />

### Label (Optional Component)

Labels are used to mark specific points in the code, such as loops, jump targets, or function entry points.

Labels typically end with a colon (:) and are used by jump or call instructions to identify where to jump or branch.

Labels are displayed differently depending on the disassembler being used. For example, in Ghidra, labels may appear as “someLabel:” or in hexadecimal format, such as “0x00401234:”. In Cutter, labels are typically prefixed with “sym.”, and are displayed as “sym.someLabel”.

### Mnemonic

The mnemonic is the instruction that tells the CPU what operation to execute, such as MOV (move data), ADD (addition), or JMP (jump).

### Operands (Optional Component)

Operands are the data or addresses on which the mnemonic (instruction) operates. The number of operands depends on the instruction type (0, 1, 2, or even 3 operands).

In x86 assembly, operands are usually registers (e.g: EAX), immediate values (e.g: 0x1044), or memory location (e.g: 1234h).

### Comments (Optional Component)

Comments start with a semicolon (;) and everything following the semicolon on the same line is ignored by the assembler.

Comments are used to explain the code, making it easier to understand and maintain.

### Operand Order

The operand order specifies where the data should go and what data should be used. Intel syntax uses the “Destination, Source” format. This means that the first operand is the destination, and the second operand is the source.

In the above example, EAX is the Destination and 5 is the Source. This instruction will move the value 5 into EAX register:

- **MOV:** The mnemonic (instruction) that tells the CPU to move data.
- **EAX:** The destination register — this is where the value will be stored.
- **5:** The source value — this is the value that will be moved into EAX.

---

## Memory Addressing Modes

A pointer is a variable or register that holds the memory address of another value. Instead of holding the value itself, it "points" to the address where that value is stored in memory.

Accessing the value at that address is called dereferencing. In x86 assembly, dereferencing is done using square brackets.

Let’s understand how it is different from immediate or register operand with an example:

### Register to Register Instruction

<img width="1383" height="268" alt="image" src="https://github.com/user-attachments/assets/221cc8af-84a3-4ca4-8eda-b91946c63060" />

In the above example, This instruction copies the value stored in the EBX register directly into the EAX register. It simply copies data between two registers without interacting with memory.

After executing these instructions:

```text
EBX = 10
EAX = 10
```

### (Indirect) Memory to Register Instruction

<img width="1607" height="282" alt="image" src="https://github.com/user-attachments/assets/21509c1b-3049-4bc9-970a-1ae5a1a02b7b" />

In this example, the last instruction dereferences EBX, treating it as a pointer to a memory address. It moves the value stored at the memory location pointed to by EBX into EAX.

The instruction does not move the value of EBX itself but rather moves the value stored at the memory address contained in EBX.

After executing these instructions:

- EBX contains the address “0x1000”.
- The memory at address “0x1000” contains the value 20.
- EAX now contains the value 20, which was read from memory at “0x1000”.

### (Direct) Memory to Register Instruction

<img width="1485" height="204" alt="image" src="https://github.com/user-attachments/assets/8505c56e-edaf-427f-9803-e8b72b574d1e" />

In this example, the instruction accesses the direct memory address “0x1000” and moves the value stored at that address into EAX. This is referred to as direct memory addressing because the address is specified directly in the instruction without using any registers.

After executing this instruction:

- If memory location “0x1000” contains the value 10, then EAX will be equal to 10.

### Effective (Calculated) Addressing Instruction

Effective Addressing (or calculated addressing) is used to compute memory addresses dynamically based on one or more registers and optional constants. The effective address is calculated using the following formula:

<img width="1354" height="142" alt="image" src="https://github.com/user-attachments/assets/7e501efb-3837-4f7d-be8e-8bab0442a596" />

- **Base:** A register that holds the base address, usually containing a starting address.
- **Index:** A register that holds an offset value, often used to step through elements in an array. (e.g: ESI)
- **Scale:** A constant multiplier (1, 2, 4, or 8) used to scale the index. (e.g: 4 for 4-byte integers).
- **Displacement:** A fixed constant value added to the address. (e.g: 8)

#### Example

<img width="1230" height="144" alt="image" src="https://github.com/user-attachments/assets/e11c94b2-656d-4dc9-b3fb-9a93591b6660" />

In this example, the effective address is calculated using a base register EBX, an index register ESI multiplied by 4, and a displacement value of 8.

<img width="1064" height="177" alt="image" src="https://github.com/user-attachments/assets/3f29e4df-e187-474b-a5cc-2ca460581017" />

This instruction will access memory at address “0x1010” and move its value into EAX.

You'll frequently come across effective (calculated) memory addressing while analyzing malware. This addressing mode is commonly used and is important to understand when performing reverse engineering.

---

## Common CPU Instructions

### Data Movement and Manipulation Instructions

<img width="1144" height="890" alt="image" src="https://github.com/user-attachments/assets/ea7b20a3-f43a-4450-a078-32904374ad08" />

### Arithmetic Instructions

<img width="1438" height="794" alt="image" src="https://github.com/user-attachments/assets/b1f36e37-6c38-46e6-91c0-32b62bb71980" />

### Control Flow Instructions

<img width="1280" height="650" alt="image" src="https://github.com/user-attachments/assets/05e1e3b0-37be-4b2b-b8b4-ea346837b145" />

<img width="1027" height="946" alt="image" src="https://github.com/user-attachments/assets/35cf31a5-96b5-4447-a8c9-6ff07d098f0c" />

---

## Conclusion

In this section, we took a fresh approach to revisit the essential concepts of x86 assembly, deepening our understanding of its intricacies. In the next section, we will install and explore the features of a disassembler, equipping ourselves with the tools necessary for effective code analysis.

---

## 🔑 Key Takeaway

Understanding x86 assembly is essential for reverse engineering and static malware analysis. Analysts use assembly to interpret CPU instructions, trace program logic, understand memory operations, identify obfuscation techniques, and uncover malicious functionality. Key concepts include Intel syntax, operand order, registers, pointers, memory addressing modes, and common CPU instructions.
