# Fundamentals of Code Analysis

Up to this point, we've covered basic static and dynamic analysis techniques to gain an understanding of malware's behavior and functionality. However, there are still areas that remain unclear—such as the specific actions the malicious file performs behind the scenes. To address these uncertainties, we'll now transition into code analysis. This phase involves examining the internal structure and code of the malware to uncover its true intent and any hidden operations. By doing so, we'll gain a deeper, more accurate understanding of its behavior at the code level.

Starting with basic static and dynamic analysis is important because it helps us get a good grasp of the malware's features and observable behavior. This initial step also points us in the right direction, showing which parts of the code deserve closer attention as we move forward with deeper analysis.

---

## Different Methods of Code Analysis

### Static Code Analysis

This method involves examining the malware’s code using a disassembler and decompiler without executing the file. It provides insight into the program’s structure, logic, and functionality at the code level.

### Dynamic Code Analysis

Dynamic code analysis takes things a step further by using a debugger to observe the malware’s execution in real-time. This approach allows analysts to step through the code, inspect the flow of execution, set breakpoints, and examine memory and register states. It offers a detailed look at how the malware operates, including behaviors like data manipulation and anti-analysis techniques that may be hidden from static analysis alone.

---

## Key Terminologies

### Disassembling

Disassembling is the process of converting binary machine-level instructions into low level assembly language, which is easier for humans to interpret. Disassemblers are tools designed for this task and go beyond basic translation by distinguishing between code and embedded data, adding comments, labels, and other helpful annotations for reverse-engineering.

### Decompiling

Decompiling takes it a step further by attempting to recreate the original high-level source code from the binary. It provides a more readable approximation of the program, usually in languages like C or C++. However, decompilers can struggle with complex or heavily obfuscated malware, which is why a strong understanding of assembly language remains crucial for in-depth analysis.

### Debugging

Debugging enables analysts to execute the code step by step, set breakpoints, and inspect memory, registers, and variables in real-time. This functionality helps in closely monitoring the program's behavior, identifying bugs, vulnerabilities, or malicious operations that aren't apparent through static analysis alone.

---

## Lifecycle of a Malware

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/2e072fa4-d1b9-44eb-be2d-e55c20ed50a8" />

The lifecycle of malware outlines the various stages that malicious software (or any software) undergoes, from its creation as source code to its execution on a target system.

### Source Code

The life cycle begins with the malware being written as source code by the attacker. This source code is written in a programming language like C, C++, Python, or assembly and includes the logic and instructions that define the malware’s intended behavior, such as payload delivery, propagation mechanisms, and evasion techniques.

### Compiler/Assembler

Once the source code is ready, it must be transformed into a format the computer can execute. For higher-level languages (like C or C++), this is done through a compiler, while assembly language code is processed by an assembler. The output is machine code, which the computer can understand. This machine code is stored in an object code format, which is a low-level, binary version of the malware’s instructions.

### Object File

At this stage, the malware exists as an object file, which is an intermediate binary file. The object file contains machine-level instructions but is not yet executable. It may include references to external libraries or functions that are needed for the malware to operate, but it still requires linking to become a complete program.

### Linker

The linker combines one or more object files, resolves external references, and links in required libraries to create an Executable File. The output is a standalone executable program or malware binary ready for execution.

### Executable File

The final output is the executable file. This file contains all the necessary code, data, and instructions for the malware to carry out its malicious actions, such as infecting the system, spreading to other systems, stealing information, or performing destructive activities.

### Load into Memory

When the malware runs, it may load dynamic libraries (e.g., DLLs) to access system functions like networking or file handling. These libraries are loaded during execution, allowing the malware to remain compact and utilize system resources without embedding all functionality in the executable.

---

## Conclusion

In this section, we examined the fundamentals of code analysis, emphasizing the importance of various analysis methods and the overall lifecycle of malware. In the next section, we will review the key concepts of x86 assembly language, including its structure and common instructions.

---

## 🔑 Key Takeaway

Code analysis provides a deeper understanding of malware by examining its internal logic and instructions. Static analysis uses disassemblers and decompilers to inspect code without execution, while dynamic analysis uses debuggers to observe program behavior at runtime. Understanding the malware development lifecycle and these analysis techniques is essential for effective reverse engineering.
