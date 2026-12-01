# Binary Analysis with Cutter
In this section, we’ll start our exploration of binary analysis with an introduction to Cutter, a powerful disassembler tool. Cutter helps us translate a binary file into assembly language, enabling us to examine the program's structure and functionality more closely.

---

## Download and Install Cutter

Visit the [Cutter disassembler download page](https://cutter.re/) and download the installer version that matches your analysis machine’s operating system. After downloading, run the installer and follow the prompts to complete the installation.

---

## Load the Sample “HelloDefenders” Binary

<img width="452" height="464" alt="image" src="https://github.com/user-attachments/assets/32c981b6-41b0-46f6-bdcd-dc82312314df" />

<img width="606" height="670" alt="image" src="https://github.com/user-attachments/assets/270006ec-67d8-47ad-a964-d2e4e6c6fbb7" />

With Cutter open, load the "HelloDefenders" sample binary file available in the `C:\Users\Letsdefend\Desktop\CourseFiles` folder to begin the analysis. This file will serve as our initial hands-on example for exploring Cutter’s interface and its capabilities.

---

## Overview of the Cutter Interface

<img width="1186" height="1038" alt="image" src="https://github.com/user-attachments/assets/b6c221b6-1566-46cb-9162-33cc4c4c3af6" />

### Top Menu Bar

The top menu bar provides access to Cutter's settings and configuration options.

### Toolbar

Just below the menu bar, the toolbar includes a search field labeled "Type flag name or address here". This field helps you navigate to specific functions, memory addresses, or flags within the binary. The toolbar also includes controls for adjusting views, stepping through code, and managing the analysis process.

### Side Panel

The side panel displays a list of functions identified within the binary. A “Quick Filter” field at the bottom of the panel allows you to filter functions based on text input, helping you quickly locate specific functions.

### Window (View) Tabs

The tabs at the bottom provide access to essential tools and views for detailed analysis:

- **Dashboard:** Offers an overview of the binary’s properties and attributes.
- **Strings:** Lists all the strings found within the binary. It is particularly useful for pivoting to interesting areas of the code by identifying suspicious strings that may indicate malicious intent.
- **Imports:** Shows the functions or APIs the binary imports, which can reveal system calls and dependencies.
- **Search:** Enables searching within the disassembled code or data, making it easier to locate specific instructions or values.
- **Disassembly:** Displays the binary’s disassembled code, which enables it to analyze its assembly instructions and control flow.
- **Graph:** Provides a graphical view of the code’s control flow, visualizing loops, branches, and function calls.
- **Hexdump:** Displays a raw hexadecimal view of the binary, providing low-level data access for deeper analysis.
- **Decompiler:** Provides a higher-level view of the code, resembling languages like C or Python, to simplify understanding compared to raw assembly.

Additional window tabs can be accessed by navigating to the "Windows" option in the top menu bar, allowing further customization of Cutter's layout.

---

## Dashboard View

<img width="826" height="906" alt="image" src="https://github.com/user-attachments/assets/abec889e-40dc-4d1a-bb97-0e88a2a279ee" />

The Dashboard Window provides an at-a-glance summary of essential information of the binary:

### File Information

Architecture (x86) and Subsystem (Windows CUI): Indicate the target system architecture and whether it’s a console-based or GUI application.

Compilation Date: Shows when the binary was created, which can correlate with known malware campaigns or the timing of emerging threats.

### Hashes

MD5, SHA1, and SHA256: Unique identifiers for the file, allowing analysts to compare and classify malware samples using threat intelligence databases.

### Entropy

Measures the randomness within the binary, where high entropy often suggests packing or obfuscation techniques, indicating attempts to evade detection or hinder static analysis.

### Libraries

Lists imported DLLs (ex: kernel32.dll, urlmon.dll), which indicate system functions used by the binary, such as file handling, memory management, and network communication, hinting at the malware’s capabilities.

### Stripped

If a binary is stripped of symbol information, it lacks function names and metadata that aid analysis. This absence complicates efforts to identify functions and analyze capabilities, requiring more advanced techniques to understand the binary’s structure and purpose.

### Analysis Info

The number of Imports and Functions can show the complexity and capabilities of the malware.

Strings often uncover embedded data such as URLs, IP addresses, or commands, providing critical clues about malware’s communication channels and control mechanisms.

---

## Functions Panel

<img width="324" height="238" alt="image" src="https://github.com/user-attachments/assets/1bf9df79-b009-4e53-ab9e-0ff662ec9b99" />

The Functions Panel categorizes functions by prefixes, helping analysts quickly identify and interpret key areas of code.

### dbg_ Functions

These functions are often related to debugging or initialization routines. In most real-world malware samples, dbg_ functions are unlikely to appear, as attackers commonly strip out debugging symbols to hinder analysis. However, if present, they may reveal setup operations or anti-debugging techniques.

### sym. Functions

Symbolic functions represent known libraries or system calls. For instance, functions like “sym.URLDownloadToFileA_20” suggest network activity, such as downloading files remotely, and can provide insights into the malware’s interactions with system APIs.

### main Function

The primary entry point of the executable, where the core logic resides. Analyzing this function is essential to understanding the primary behavior and intent of the malware.

### Fcn. (unnamed) Functions

These generic functions lack identifiable names, either because the disassembler couldn’t determine them or due to missing symbol information. They may still play crucial roles in the malware’s operation and warrant further investigation.

---

## Strings View

<img width="842" height="328" alt="image" src="https://github.com/user-attachments/assets/5575aa04-3924-4e67-bd91-4a57ab3790d9" />

The Strings tab displays a list of strings found within the binary, similar to results obtained during basic static analysis. By filtering this view to the “.rdata” section, which stores read-only data, you can often uncover key strings such as URLs, file paths, or command strings embedded within the malware.

<img width="852" height="115" alt="image" src="https://github.com/user-attachments/assets/262e2f94-ed78-40ed-9f7d-af022875a977" />

Double-clicking a string takes you to its memory address in the disassembly view, allowing you to observe where it’s stored in the binary. In this example, the string (URL) is located at the virtual memory address “0x00404000” in the “.rdata” section, which is typically reserved for read-only data.

---

## X-Refs (Cross-References)

X-Refs shows where a specific element (ex: function, string, or variable) is used within the binary.

<img width="1219" height="477" alt="image" src="https://github.com/user-attachments/assets/7dd9225f-9400-4898-8d6e-547a7aa8f242" />

In the example above, the X-Refs window shows that the string located at address “0x00404000” (a URL) is referenced at “0x00401536” within the “_downloadFile()” function. This helps to understand how the program interacts with resources.

As previously mentioned, strings are often an effective starting point for malware analysis because they can provide immediate insights into the binary’s behavior. Strings such as APIs, URLs, file paths, IP addresses, or commands serve as entry points, guiding analysts to relevant sections of the code. By examining X-Refs, analysts can trace the usage of these strings, uncovering further details about the malware’s functionality, communication channels, and internal processes.

---

## Disassembly View

To begin analyzing the program's flow, select the “main” function from the “Functions” panel and navigate to the “Disassembly” tab. The disassembly view presents low-level assembly instructions, providing an in-depth look at the binary’s execution path.

<img width="947" height="529" alt="image" src="https://github.com/user-attachments/assets/5db0d40a-a133-4ea9-a53c-cff28d096c96" />

### In the Disassembly Window

- **Comments:** Annotated comments provide additional context about the code.
- **Memory Address:** Each instruction is linked to a memory address (ex: 0x0040157b), which helps track the sequence of code execution.
- **Operation (mnemonic):** The assembly operation (ex: push, mov, call) specifies the action taken, such as data manipulation or function calls.
- **Source and Destination Operands:** Instructions like MOV involve a source operand (the data to be moved) and a destination operand (where the data will be placed).
- **Control Flow Arrows:** Colored arrows illustrate the control flow paths, showing how execution jumps or branches between different code sections. These paths help visualize loops, conditionals, and function calls within the program.

---

## Graph View

The Graph View offers a visual representation of a function's control flow, making it easier to understand the program’s structure and logic. When you select the “main” function and open the “Graph” tab, Cutter organizes the code into a flowchart-like layout, where basic blocks are connected by arrows. This visualization is especially helpful for tracing execution paths in complex binaries.

<img width="1925" height="622" alt="image" src="https://github.com/user-attachments/assets/a921338e-1e69-418d-87d5-6ef8446668ae" />

- **Basic Blocks:** Each rectangular box in the graph represents a basic block, which is a sequence of instructions with a single entry and exit point.
- **Control Flow Arrows:** Colored arrows indicate how control flows between blocks. Green arrows represent successful branches, while red arrows indicate failed conditions.

---

## Hexdump View

The Hexdump View shows the raw hexadecimal representation of the binary, alongside its ASCII equivalent and memory addresses:

<img width="1059" height="498" alt="image" src="https://github.com/user-attachments/assets/18cd9e4c-ac7a-4f05-a93c-74acafc6991c" />

### Packed or Encrypted Sections

The Hexdump view can help detect packed or encrypted areas by revealing irregular byte patterns or sections with high entropy. Such patterns often indicate attempts to obfuscate or conceal malicious functionality.

### Manual Inspection and Byte Modification

Analysts can inspect specific byte sequences manually or even modify certain bytes to test changes in program behavior, useful for exploring how the binary responds to altered data.

---

## Decompiler View

<img width="761" height="709" alt="image" src="https://github.com/user-attachments/assets/49db8888-d899-4faf-bdf0-4f8d84b68758" />

The Decompiler translates low-level assembly or machine code back into a high-level language by inferring data types, control flow, and logic.

However, due to the nature of compilation and optimization:

- **Original Source Code Information is Lost:** Variable names, comments, and some structural information are removed during compilation, making it difficult for decompilers to recreate the exact source code.
- **Control Flow and Functionality Gaps:** Decompilers can misinterpret or simplify control flow statements, especially with complex branching or jumps (ex: goto statements or dynamic function calls), resulting in inaccuracies.

While decompiled output is invaluable for understanding a binary’s overall logic, it is an approximation rather than an exact replica of the original code. These limitations mean that the Decompiler View should be used alongside other analysis methods, as it may not fully capture or may even alter certain behaviors of the program.

---

## Conclusion

In this section, we explored the interfaces and functionalities of the Cutter disassembler, gaining valuable insights into its tools and features. In the next section, we will delve into how various code constructs are represented in assembly language, enhancing our ability to interpret and analyze the code effectively.

---

## 🔑 Key Takeaway

Cutter provides a practical environment for static binary analysis by allowing analysts to inspect disassembled instructions, functions, strings, cross-references, control flow, raw hexadecimal data, and decompiled code. Understanding how to navigate these views helps analysts identify suspicious functionality, trace program behavior, and build a clearer picture of a binary's purpose.
