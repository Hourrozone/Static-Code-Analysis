

# Intricacies of Functions in Assembly

## Functions in Assembly

A function in computing is a self-contained block of code designed to perform a specific task. When using a function, there are three key elements involved:

- **Arguments:** These are the data passed into the function, usually via registers or pushed onto the stack by the calling code. The arguments provide the necessary information for the function to operate effectively.
- **Function Body:** This section contains the code that defines what the function does. It includes the logic and steps that will be executed to complete the desired task using the provided arguments.
- **Return Value:** After the function completes its execution, it typically places the result in a register (often EAX in x86 architecture) so the calling code can access the function's output.

When a function is called, the CPU uses a jump instruction to branch to the function's code. Before jumping, it saves the current address (the return address) on the stack. After the function executes, the CPU retrieves this address to continue processing from where it left off.

## Example Function

<img width="1146" height="678" alt="image" src="https://github.com/user-attachments/assets/d7b24468-c3b9-4f68-b214-6abe4a12c394" />

This program demonstrates a simple function that prints an employee's details (name, age, and ID) using the “EmployeeDetails” function. The “EmployeeDetails” function receives a string (for the name) and two integers (for age and ID), then prints them in a formatted manner.

## Assembly Representation of the EmployeeDetails Function

<img width="891" height="479" alt="image" src="https://github.com/user-attachments/assets/5d2aa2e0-0500-4ad4-9b20-d33730446684" />

The corresponding disassembled code for the “EmployeeDetails” function illustrates how this operation is implemented at the assembly level. Let's delve into the different sections of the disassembled code for a deeper understanding of how each part functions.

### Prologue

The prologue consists of a set of instructions executed at the start of a function. Its primary purpose is to establish the function's environment by creating a stack frame for it to operate in.

A stack frame is a section of the stack memory that holds all the information needed for a function to execute.

<img width="727" height="144" alt="image" src="https://github.com/user-attachments/assets/dbb8fd43-d75a-4f62-a7d6-21691c40e4b6" />

- **Save the Old Base Pointer (EBP):** The current value of the base pointer (EBP) is pushed onto the stack. This action preserves the previous stack frame, allowing the calling function to restore it later.
- **Set Up the New Base Pointer:** The base pointer is updated to the current stack pointer (ESP), indicating the start of the new function's stack frame. This update simplifies the referencing of function arguments and local variables throughout the function.
- **Allocate Space for Local Variables:** The stack pointer is adjusted (typically by subtracting a specified value) to reserve space for the function's local variables. This allocation ensures that the function has the necessary memory to store temporary data during execution.

### Epilogue

The epilogue consists of a set of instructions executed at the end of a function. Its primary responsibility is to clean up the stack frame and return control to the caller.

<img width="968" height="104" alt="image" src="https://github.com/user-attachments/assets/4468c9de-4134-47b7-8928-67a85914a584" />

- **Deallocate Local Variables:** The stack pointer (ESP) is restored to its original state, releasing the space used by local variables.
- **Restore Registers and Clean Up the Stack Frame:** The base pointer (EBP) is popped from the stack, restoring the previous stack frame.
- **Return to the Caller:** The return address (stored on the stack) is popped, and the RET instruction is executed, transferring control back to the calling function.

The `LEAVE` instruction is shorthand for two actions:

```asm
mov esp, ebp
pop ebp
```

- `mov esp, ebp` restores the stack pointer to its original value.
- `pop ebp` restores the base pointer to its previous state.

The `RET` is shorthand for:

```asm
pop eip
```

This pops the return address from the stack.

## Call Conventions

Function call conventions define how functions receive arguments, return values, and manage resources like the stack and registers during a function call. These conventions ensure proper interaction between functions, even when compiled by different compilers or adhering to different standards. The most common call conventions in assembly include `cdecl`, `stdcall`, and `fastcall`.

### Argument Passing

- **cdecl and stdcall:** In both of these conventions, arguments are pushed onto the stack from right to left. This means the last argument is pushed first, allowing the function to access the arguments in the correct order.
- **fastcall:** This convention optimizes argument passing by using registers (typically ECX and EDX) for the first few parameters. Any remaining arguments are passed on the stack, combining the benefits of both methods for efficient calling.

### Stack Cleanup

- **cdecl:** The caller is responsible for cleaning up the stack after the function call. This allows for more flexibility, especially with functions that have variable arguments.
- **stdcall and fastcall:** The callee (the called function) handles stack cleanup. This simplifies the caller's code but requires that the function adhere strictly to the convention.

In all three conventions, the return value is stored in the EAX register. Cdecl is commonly used in C libraries and for functions with variable arguments, stdcall is mainly used by the Windows API, and fastcall is used in performance-sensitive scenarios to minimize function call overhead.

## Right to Left Argument Passing

In the right to left argument passing convention, function arguments are pushed onto the stack in reverse order. This means the last argument is pushed first, followed by the second-to-last, and so on, until the first argument is pushed last.

For example, consider the `EmployeeDetails(char *name, int age, int id)` function. In this case, the `id` argument will be pushed onto the stack before `age` or `name`.

<img width="1654" height="594" alt="image" src="https://github.com/user-attachments/assets/9e584c68-d70e-42e4-9b15-56f1b2b943b8" />

In the above image, you can observe that the last argument (1) is pushed onto the stack first, followed by the second-to-last argument (44), and finally the first argument (LetsDefend).

<img width="900" height="472" alt="image" src="https://github.com/user-attachments/assets/88cc8aba-0cb7-44c0-b7f8-932692982a6a" />

**(Stack)**

This order ensures that when the function accesses its arguments via the stack, the first argument (for `name`) is at the highest address, followed by `age`, and then `id`. This aligns perfectly with how the function expects to access these arguments based on their stack offsets.

## MOV vs PUSH

In assembly language, function arguments are often placed on the stack before a function call. There are two primary methods to achieve this: using the PUSH instruction or the MOV instruction. Each approach has distinct characteristics and implications for how the stack is managed during function calls.

### MOV

The MOV instruction provides direct control over where data is placed, but it does not automatically adjust the stack pointer. This means that when MOV instruction is used to place arguments onto the stack, the stack pointer (ESP) must be manually adjusted beforehand using the SUB or ADD instructions to reserve the necessary space.

<img width="742" height="234" alt="image" src="https://github.com/user-attachments/assets/5cd692e5-0115-4169-9ba6-6282eedc50e4" />

1. **Adjust the stack pointer manually:** The SUB instruction is commonly used to reserve the necessary space for the arguments.
2. **Store the value:** The arguments are placed at the appropriate memory address relative to the adjusted stack pointer.

### PUSH

Unlike MOV, the PUSH instruction automatically decrements the stack pointer (ESP), moving it down by the size of the operand (usually 4 bytes for a 32-bit architecture). The operand (argument) is then stored at the new location pointed to by the stack pointer.

<img width="743" height="156" alt="image" src="https://github.com/user-attachments/assets/7d100988-dc2a-4b14-a622-8eef413d7135" />

The choice between MOV and PUSH to pass arguments ultimately depends on the compiler used to compile the program. Different compilers might generate different assembly instructions based on optimization settings and calling conventions. Understanding both methods is essential for malware analysts, as it enables accurate interpretation of the assembly code.

## Conclusion

In this section, we explored the core aspects of functions in assembly language, gaining insights into their structure and conventions. In the next two sections, we will dive into dissecting a sample HelloDefenders binary, allowing us to examine additional elements of code while reinforcing the concepts we have learned thus far.

## 🔑 Key Takeaway

Understanding functions in assembly requires recognizing how arguments are passed, how stack frames are established and cleaned up, and how calling conventions manage function interactions. The prologue and epilogue define the function's stack-frame lifecycle, while conventions such as `cdecl`, `stdcall`, and `fastcall` determine argument passing and stack cleanup responsibilities. Knowing the differences between `MOV` and `PUSH` also helps malware analysts interpret how compilers prepare function arguments before a call.

