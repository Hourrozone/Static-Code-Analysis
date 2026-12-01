

# Analyzing HelloDefenders Sample - 2

## Analyzing “_downloadFile” Function

<img width="1131" height="821" alt="image" src="https://github.com/user-attachments/assets/73d6c5c6-c7d7-4df7-9c87-41843091c7b3" />

In this section, we'll break down each component of the custom “_downloadFile” function, which is invoked by the true block of the program.

### Function Declaration

<img width="695" height="357" alt="image" src="https://github.com/user-attachments/assets/3333602b-11a3-4002-bd99-1ba91fab27f4" />

This section of the disassembly presents the declaration of the custom “_downloadFile” function, along with the details of the local variables allocated on the stack. Following the declaration, you'll find the function prologue, which is structured similarly to the one observed in the main function, establishing the necessary environment for the function’s execution.

### Core of the Function

<img width="1253" height="396" alt="image" src="https://github.com/user-attachments/assets/3145211e-eaf0-402b-addc-2a44fc385690" />

**[A] Calling the Windows API Function:** This instruction calls the “URLDownloadToFileA” Windows API Function. According to the Microsoft documentation, this function takes five arguments.

<img width="598" height="302" alt="image" src="https://github.com/user-attachments/assets/6669bdb6-c96f-47a8-9bef-e3dea3303c36" />

**[B] Initializing Local Variables:** The address “0x404000” and “0x40404b” are stored in the local variables “var_10h” and “var_14h”, respectively.

These addresses point to a URL and a filename that will be used to carry out “URLDownloadToFile” operation.

<img width="1108" height="101" alt="image" src="https://github.com/user-attachments/assets/ce035e82-ec84-4bfe-89b5-ca12c2d02d48" />

**[C] Loading the Filename:** The value of “var_14h” (which points to the string `"downloaded_file.txt"`) is loaded into “var_34h”.

**[D] Loading the URL:** Similarly, the value of “var_10h” (which points to the URL) is loaded into “var_38h”. The code copies values from into new stack variables to ensure proper argument passing for the “URLDownloadToFileA” function.

**[E] Preparing Function Arguments:** The arguments for the “URLDownloadToFileA” function are prepared in the “Right-To-Left Argument passing order”.

<img width="640" height="261" alt="image" src="https://github.com/user-attachments/assets/dbb46a04-7083-4b48-9945-2791451acaeb" />

From this analysis, we understand that the “_downloadFile” function downloads a file from the specified URL and saves it as `"downloaded_file.txt"` using the “URLDownloadToFileA” Windows API function.

### _downloadFile - Epilogue

<img width="556" height="218" alt="image" src="https://github.com/user-attachments/assets/7f9fc904-dfb2-46ba-bb0c-81ef6fc101d4" />

In the epilogue of the “_downloadFile” function, the value in the EAX register is checked to determine the success or failure of the previous operation. If EAX is non-zero, AL is set to 1, indicating success; if zero, AL is set to 0, indicating failure. The leave instruction then cleans up the stack frame by restoring the previous base pointer and deallocating local variables. Finally, the function returns to its caller, with the result—either 1 for success or 0 for failure.

This marks the end of the “_downloadFile” function.

---

## Main Epilogue

<img width="612" height="146" alt="image" src="https://github.com/user-attachments/assets/11bb9bca-18d5-487d-a1cb-2cd4c3d1584a" />

After the execution of the “_downloadFile” function, control returns to the “main” function, where the program transitions to its epilogue. In this section, the final cleanup tasks are performed before the program terminates.

---

## False Block

The “false block” refers to the portion of code that was skipped because the conditional jump evaluated to true, resulting in the program taking a different execution path.

<img width="1237" height="387" alt="image" src="https://github.com/user-attachments/assets/56ba1697-a766-494d-8664-713baec6a991" />

**[A] Preparing the String Argument:** The address of the string `"The program did not make a jump."` (located at “0x404078”) is moved into the stack pointer (ESP), preparing it as an argument for the “puts” function.

**[B] Calling puts():** The program then calls the puts() function to print the string `"The program did not make a jump."`

**[C] Setting the Return Value:** After printing the message, the return value of the function is set to 0.

**[D] Unconditional Jump:** Finally, the code performs the unconditional JMP instruction to address “0x4015ce”. This jump leads to the main function’s epilogue, where the cleanup tasks are performed before the program terminates.

---

## Decompiled Code

<img width="912" height="663" alt="image" src="https://github.com/user-attachments/assets/c47cf4a8-c4d3-4fa0-a58d-9dca44f6735b" />

The decompiled code of the program can be a helpful reference for understanding some assembly instructions. By looking at the high-level code, you can get a clearer picture of what each assembly instruction is doing. This comparison allows you to see how the program's logic translates from a more human-readable format to the lower-level assembly language. It makes it easier to grasp how the various parts of the code work together and can clarify the overall behavior of the program.

---

## Summary of HelloDefenders Binary

In summary, the HelloDefenders binary performs the following actions:

- **Condition Check:** The program evaluates a condition based on the comparison.
- **True Condition:** If the condition is true, the program prints the message “Jumped to the skip label.” Then, it downloads a file from the URL `https://file-examples[.]com/wp-content/storage/2017/02/file-sample_100kB.doc` and saves it locally as `"downloaded_file.txt"`.
- **False Condition:** If the condition is false, the program prints the message `"The program did not make a jump"` and then exits.

---

## Conclusion

Analyzing disassembled code can be overwhelming, even for a relatively simple program like “HelloDefenders”. Examining every single instruction of a malicious program is often impractical. Instead, concentrating on the overall functionality of the program proves to be much more effective.

In this section, we successfully completed our analysis of the HelloDefenders binary, consolidating our understanding of its functionalities. In the next two sections, we will begin exploring a real ransomware sample, which will allow us to understand the workings of malware directly from its original code.

**Disclaimer:** The malware samples we’ll be using in the next two sections are inherently malicious. Please make sure to access them only on your dedicated analysis machine and keep them away from your personal or work devices.

---

## 🔑 Key Takeaway

The HelloDefenders binary demonstrates how to trace program execution across multiple functions, interpret Windows API calls, and understand conditional branches. Its `_downloadFile` function uses `URLDownloadToFileA` to retrieve a file from a specified URL and save it locally. By combining disassembly, function analysis, and decompiled code, analysts can reconstruct a binary's overall behavior without examining every instruction individually.

