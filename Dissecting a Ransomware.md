

# Dissecting a Ransomware

> **Disclaimer:** The malware sample used in this section is inherently malicious. Accessing it on your personal or work devices could lead to serious consequences. Please make sure to only work with it on a secure analysis machine.

In this section, we will delve into the analysis of a ransomware sample. To follow along, locate the binary file named `C:\Users\Letsdefend\Desktop\CourseFiles\RansomwareSample.malz` in the lab machine.

Typically, we would gather as much information as possible about the malware using basic static and dynamic analysis methods before diving into the disassembled code. This preliminary analysis aids in understanding the disassembled code and the malware's behavior. However, in this section, we will skip the initial phase and dive straight into analyzing the disassembled code.

---

## Main Function

<img width="1684" height="748" alt="image" src="https://github.com/user-attachments/assets/4c0bf8d0-c139-4c6f-9950-958fb5a0d824" />

Let’s start our analysis at the “main” function of the malware. At the beginning of the `main()` function, we can observe the stack layout and the usage of local variables.

### Prologue

<img width="560" height="128" alt="image" src="https://github.com/user-attachments/assets/6b9389e0-26d4-49c8-bccb-179b673a36cd" />

#### Stack Allocation and Register Saving

The program allocates 80 bytes of space on the stack using the instruction `sub esp, 0x50` for local variables.

Registers ESI and EDI are pushed onto the stack, which is a common practice to preserve their values for later restoration.

### Load URL into Memory

<img width="1517" height="165" alt="image" src="https://github.com/user-attachments/assets/d60fb9ca-cce0-441b-992c-af65ab9f6e01" />

1. The instruction moves the value `0xe` (which is 14 in decimal) into the ECX register. This register will be used as a counter in the later operations.
2. The address of the URL string (`0x004313d0`) is loaded into the ESI register. By navigating to this address, we can see the full URL and the length of the string.

<img width="1356" height="73" alt="image" src="https://github.com/user-attachments/assets/20d35a4d-eb36-4622-a107-d3bbd16bb205" />

3. The effective address of the local stack variable `var_8h` is loaded into the EDI register. This register will later be used as a destination pointer for copying the URL.
4. This instruction performs an exclusive OR (XOR) operation on the EAX register with itself, which effectively sets EAX to `0`. This is a common practice for operations like string handling or clearing memory.

<img width="1367" height="119" alt="image" src="https://github.com/user-attachments/assets/be011f12-fd2a-4481-bdb4-bc2d57a46263" />

**[1] Rep (repeat):** Implicitly uses the ECX register to determine the number of iterations, repeating the following string operation (such as `movsb`, `movsd`, etc.) until ECX reaches zero.

**[2] MOVsb/MOVsd:** Moves single/double byte from source to destination.

Repeats the `movsd` operation (moving 32-bit dwords) from the source (pointed to by ESI, which contains the URL) to the destination (pointed to by EDI, the local buffer `var_8h`). This repeats 14 times (as set by `ecx = 0xe`), moving 14 dwords (56 bytes) from ESI to EDI.

As observed earlier, the address `0x004313d0` indicates that the length of the string is 57 bytes. The next instruction will move the last (null) byte to the local buffer, completing the transfer of all the 57 bytes of the string. After this operation, the local buffer (at `var_8h`) will contain the URL string.

Finally, a single byte is moved from the address in ESI (the source URL) to the address in EDI (the local buffer). This instruction copies the null terminator (`\0`), marking the end of the string.

The corresponding decompiled code provides a clearer understanding of the operations performed:

<img width="429" height="243" alt="image" src="https://github.com/user-attachments/assets/3a52f538-765b-4242-a750-5b670035cac0" />

---

## Network Initialization

<img width="1171" height="336" alt="image" src="https://github.com/user-attachments/assets/60826cd4-03ef-49ce-8954-83ada3e74a33" />

This section of the code prepares for establishing an HTTP connection using the Windows WinInet API. To fully understand the parameters required by the API, we can refer to the [Microsoft documentation for InternetOpenA](https://learn.microsoft.com/en-us/windows/win32/api/wininet/nf-wininet-internetopena).

<img width="840" height="332" alt="image" src="https://github.com/user-attachments/assets/4971fbf8-2594-489d-b1f6-0dd148aeb9bf" />

First, the code pushes several NULL values (`eax = 0`) onto the stack for optional parameters like additional flags, proxy settings, and proxy bypass rules, indicating that no specific values are provided for these options. Next, it pushes the value `1`, which corresponds to direct internet access (`INTERNET_OPEN_TYPE_DIRECT`), meaning the malware will connect directly to the internet without a proxy. Finally, another NULL value is pushed for the user agent string (`lpszAgent`), and then the `InternetOpenA` function is called.

---

## Opening the URL

<img width="1138" height="404" alt="image" src="https://github.com/user-attachments/assets/3216651a-ecdb-4d6d-a565-1f829e097558" />

In this section, the malware prepares to open the specified URL by pushing various parameters onto the stack before invoking the `InternetOpenUrlA` function. The malware first pushes various arguments onto the stack, including NULL values for context, headers, and header length, indicating it doesn't need special headers or context for this request. It then sets the flags to `0x84000000`, which is a combination of `INTERNET_FLAG_NO_CACHE_WRITE` and `INTERNET_FLAG_RELOAD`. This setting prevents the result from being cached, meaning the content fetched from the URL will not be stored locally.

Next, the URL, which is stored in the local variable `var_14h`, is passed as an argument. Then, the internet session handle, which was returned by the previous `InternetOpenA` call and is stored in the ESI register, is also pushed onto the stack as part of the function's arguments. Finally, the `InternetOpenUrlA` function is invoked to open the specific URL using the arguments that have been prepared on the stack.

---

## ClosingHandle

<img width="1192" height="172" alt="image" src="https://github.com/user-attachments/assets/08f3f218-ae5e-4f2f-8e9e-8103558d4ea8" />

The last part of the internet operation, the malware prepares to clean up the connection by calling `InternetCloseHandle`. After attempting to open the URL using the `InternetOpenUrlA` function, the malware stores the resulting handle in the EDI register, which indicates whether the URL connection was successful or not. It then prepares to close the internet session by pushing the session handle received from `InternetOpenA` (stored in ESI) onto the stack and then moves the `InternetCloseHandle` function’s address into the ESI register.

---

## Decision Maker

<img width="810" height="129" alt="image" src="https://github.com/user-attachments/assets/102df9c2-2757-4f2a-8aab-86f966970bc3" />

In this segment of the code, the EDI register holds the return value from the `InternetOpenUrlA` function, which attempts to open the specified URL. The code checks if the URL was successfully opened by testing whether EDI contains a non-zero value (`JNE`). If the URL was successfully opened (indicated by a non-zero value in EDI), the program jumps to a section of the code, where it will perform resource cleanup and exit from the program. However, if the connection to the URL fails (when EDI contains zero), the program continues its execution without jumping, proceeding with its malicious activities.

<img width="825" height="440" alt="image" src="https://github.com/user-attachments/assets/c83d93a2-f12f-4871-a25a-2c1e566c4d26" />

In the accompanying graph view, we can better understand the flow of the program. The JNE instruction determines whether the URL was successfully opened. If the JNE condition is true (the URL was opened successfully), the program jumps to the block on the right, where it performs resource cleanup and exits gracefully, avoiding any malicious activity. However, if the JNE condition is false (the URL could not be opened), the program proceeds with the block on the left. Here, we observe a `call fcn.00408090` instruction, which is responsible for executing all the malicious operations.

From this analysis, we can conclude that the attempt to access the specified URL functions as the kill switch of the program. This kill switch mechanism acts as a safeguard, allowing the malware's activities to be stopped under certain conditions.

---

## Conclusion

In this section, we initiated our analysis of the ransomware binary, uncovering its foundational elements. In the next section, we will delve deeper into its operations by examining the nefarious function responsible for the malicious activities.

---

## 🔑 Key Takeaway

The ransomware sample uses the Windows WinInet API to attempt to access a specified URL before executing its main malicious routine. The result of `InternetOpenUrlA` is checked through the EDI register: a successful connection triggers cleanup and program termination, while a failed connection allows execution to continue into `fcn.00408090`. This behavior acts as a kill switch, demonstrating how network checks can control whether malware proceeds with its payload.

