# Dissecting a Ransomware - 2

> **Disclaimer:** The malware sample used in this section is inherently malicious. Accessing it on your personal or work devices could lead to serious consequences. Please make sure to only work with it on a secure analysis machine.

---

## Nefarious Entry Point

<img width="1281" height="810" alt="image" src="https://github.com/user-attachments/assets/9a048c28-8f09-499d-9568-e51b177abb94" />

In the previous section, we explored how ransomware makes an `InternetOpenUrlA` API call to check if a domain is operational. If the domain is not accessible, the execution flows into the block of code where the function `fcn.00408090` resides. We will refer to this function as the **Nefarious Entry Point**.

When we take a closer look at the **Nefarious Entry Point** in the Graph view, we notice a variety of function calls and conditional jumps. This function essentially acts as the gateway to the malicious activities that the ransomware intends to carry out.

---

## Retrieve Path of the Executable

<img width="1099" height="178" alt="image" src="https://github.com/user-attachments/assets/54ad84bf-6b05-43e6-aa92-a83d1706ad49" />

In the beginning of the function, the program prepares to call the `GetModuleFileNameA` function, which is used to retrieve the full path of the executable file for a specified module, or the current process if no module is specified.

To set up this call, the program first pushes three arguments onto the stack:

- **Buffer Size:** It specifies the size of the buffer (260 bytes) that will hold the filename.
- **Filename Address:** The address `0x70f760`, where the filename will be stored, is also pushed onto the stack.
- **Module Path:** A NULL handle (`0`) is provided, indicating that the program is querying information about its own module—the currently running executable.

Once all the arguments are in place, the `GetModuleFileNameA` function is called. This function retrieves the full path of the current executable and stores it in the specified buffer at address `0x70f760`.

---

## Argument Check

<img width="1582" height="332" alt="image" src="https://github.com/user-attachments/assets/111479ec-c877-408a-8f78-f10b0c512388" />

This section of the code checks the number of command-line arguments passed to the program. First, the `__p___argc` function is called to retrieve the count of arguments (`argc`). The program then compares the value of `argc` to `2`.

If there are less than two arguments, the program follows the path on the left side of the graph, calling a function at `fcn.00407f20`, performing stack cleanup, and returning, which likely corresponds to its default behavior.

However, if there are at least two arguments (Jump if Greater or Equal), the program jumps to a different section of the code at `0x4080b9`.

---

## The fcn.00407f20 Function

<img width="460" height="312" alt="image" src="https://github.com/user-attachments/assets/5e680890-dbbc-4226-bd07-9542badfd21b" />

The function `fcn.00407f20` appears to act as an intermediary or utility function. It invokes two other functions (`fcn.00407c40` and `fcn.00407ce0`) and then returns control to the caller. Let’s delve into the first function call, `fcn.00407c40`.

### The fcn.00407c40 Function

<img width="1528" height="350" alt="image" src="https://github.com/user-attachments/assets/723d713d-730b-46d8-b2e2-f611069c2dae" />

In this section, the program prepares to format a string using the `sprintf` function. It utilizes the format string `"%s -m security"`, located at the address `0x431330`, and inserts the full path to the executable, which was previously stored at `0x70f760` using the `GetModuleFileNameA` function. The resulting formatted string will look something like `"path\to\the\executable.exe -m security"`. The final formatted result will be stored in the buffer pointed to by EAX.

<img width="1273" height="179" alt="image" src="https://github.com/user-attachments/assets/e7c5efe5-b2ef-4c50-99da-7c2077b72184" />

Following the formatting of the string, the program calls `OpenSCManagerA` to obtain a handle to the Service Control Manager (SCM) on the local machine. It requests full access rights (`0xf003f`), which allows it to manipulate services, such as creating or modifying them. After the function call, the handle returned by `OpenSCManagerA` is moved from EAX into the EDI register.

<img width="1428" height="698" alt="image" src="https://github.com/user-attachments/assets/0e4df1ca-b3cf-4736-8ee1-96852af5890c" />

If EDI is zero, indicating that the `OpenSCManagerA` call failed and the handle to the Service Control Manager (SCM) was not obtained, the program jumps to the instruction at address `0x407cca`. In this block, the program performs cleanup tasks, including resetting the EAX register to zero, deallocating the stack space used, and returning control to the caller.

However, if the `OpenSCManagerA` call succeeds (meaning EDI contains a valid handle), the program proceeds to create a new service.

<img width="1194" height="339" alt="image" src="https://github.com/user-attachments/assets/cfd8cee7-b299-4da5-a305-185f3af79f46" />

The address of the `lpBinaryPathName`, located at `esp+0x54` as indicated by the comment at the start of the function, is loaded into ECX and then pushed onto the stack. This is the path to the executable file that the new service will run.

- **dwErrorControl = 1:** This indicates that if the service fails to start, the system will log an error but continue with the boot sequence.
- **dwStartType = 2:** Indicates that the service will be started automatically during system startup.
- **dwServiceType = 0x10:** Represents a WIN32_OWN_PROCESS service type, meaning the service will run in its own process.
- **dwDesiredAccess = 0xf01ff:** Indicates full access rights for the new service.
- **lpDisplayName = "Microsoft Security Center 2.0 Service":** This is the display name of the service as shown in the Services control panel.
- **lpServiceName = "mssecsvc2.0":** This is the name of the service’s registry key.
- **SC_handle = edi:** Passes return value of `OpenSCManagerA` as the handle to the SCM.

The `CreateServiceA` function creates a new service with the service name `mssecsvc2.0`, the display name `Microsoft Security Center 2.0 Service`, and a configuration that grants full access and ensures the service starts automatically on boot. Afterward, the address of `CloseServiceHandle` is stored in EBX, and the result of the `CreateServiceA` call (the service handle) is saved in ESI for further use.

<img width="1533" height="771" alt="image" src="https://github.com/user-attachments/assets/078bbd15-9a0d-4057-814e-e13a30c52247" />

The program then checks whether `CreateServiceA` successfully created the new service. If the result in ESI is zero (indicating failure), the program jumps to `0x407cbb` to perform cleanup tasks and return without attempting to start the service.

However, if ESI is non-zero value, signifying that the service was successfully created, the program proceeds to start the newly created service.

- **lpServiceArgVectors = NULL:** No command-line arguments will be passed to the service upon startup.
- **dwNumServiceArgs = 0:** Specifies that there are no command-line arguments to provide.
- **hService = esi:** This assigns the handle of the newly created service from ESI.

After starting the service, the program pushes the handle to the service (ESI) onto the stack and calls `CloseServiceHandle` (using the address stored in EBX). This ensures that the handle is closed and the resources associated with the service are released. Finally, the program performs cleanup tasks and returns control to the caller.

---

## Conclusion

In this section, we continued our analysis of the ransomware sample by examining its nefarious entry point, identifying the pivotal moment where the binary creates a new service within the system. We encourage you to explore this malware further, deepening your understanding of its operations and the various malicious activities it employs.

---

## 🔑 Key Takeaway

The ransomware's nefarious entry point demonstrates how malware can establish persistence through Windows services. The analyzed function retrieves the executable's path, checks command-line arguments, accesses the Service Control Manager through `OpenSCManagerA`, and attempts to create and start a service named `mssecsvc2.0`. Understanding these API calls and their arguments helps malware analysts identify service-based persistence mechanisms and trace how malicious programs prepare themselves to run automatically.

