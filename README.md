# Windows Security Auditor & Vulnerability Analyzer

A lightweight, high-performance system utility written in modern C++ utilizing the native Windows API (WinAPI). This tool is designed for security engineers, system administrators, and SOC analysts to perform local security audits, identity access management reviews, and network vector analysis on Windows hosts.

## 🚀 Key Features & Cybersecurity Logic

The tool performs deep architectural scanning across three critical defensive layers of the Windows operating system:

1. **User Access Management Audit (`user_manager`)**
   - **Mechanism:** Queries the OS kernel via `NetLocalGroupGetMembers` by locating the well-known SID `S-1-5-32-544` (Built-in Administrators).
   - **Security Value:** Detects hidden, ghost, or unauthorized accounts with local admin privileges. Raises an `[WARN]` alert if the administrator count exceeds the safe baseline (more than 2 profiles).

2. **System Policy & OS Hardening Audit (`system_policy`)**
   - **Mechanism:** Interrogates the Windows Registry (`HKEY_LOCAL_MACHINE`) using `RegOpenKeyExA` and `RegQueryValueExA` to audit the `EnableLUA` parameter.
   - **Security Value:** Verifies the status of User Account Control (UAC). If disabled (`0`), flags it as a `[CRITICAL]` risk, as it allows malware to silently elevate privileges without user interaction.

3. **Network Vector & Attack Surface Analysis (`network_manager`)**
   - **Mechanism:** Requests active socket tables directly from the kernel memory via a secure two-step call to `GetExtendedTcpTable`, leveraging thread-safe `inet_ntop` for conversion.
   - **Security Value:** Filters and extracts ports running in `MIB_TCP_STATE_LISTEN` mode. Performs analytical risk scoring:
     - **`[CRITICAL]`**: Port 445 (SMB) exposed to `0.0.0.0` (target for wormable exploits like WannaCry/EternalBlue).
     - **`[HIGH]`**: Ports 135/139 (RPC / NetBIOS) open to external interfaces (risk of reconnaissance and lateral movement).
     - **`[MEDIUM]`**: Third-party or unknown PIDs opening listeners to the global network.
     - **`[LOW]`**: Secure local loopbacks (`127.0.0.1`).

4. **Automated Report Generation (`report_generator`)**
   - **Mechanism:** Aggregates loosely-coupled analytical telemetry and streams it into a structured forensic text file using C++ `<fstream>`.

## 🛠️ Architecture & Secure Coding Best Practices

The codebase is built following professional system programming standards:
- **Resource Leak Protection:** Implements rigorous handle validation and guarantees proper clean-up via `RegCloseKey()` and `free()` for dynamic heap memory allocations.
- **Input Validation & Crash Prevention:** Uses `std::string` for menu routing to mitigate buffer overflows and unexpected input bugs (e.g., handles double-digit inputs like `11` cleanly without ghost function execution).
- **Compilation Optimization:** Employs `#define WIN32_LEAN_AND_MEAN` to exclude legacy bloatware, ensuring explicit header dependency ordering (`<WinSock2.h>` -> `<Windows.h>`) and eliminating type definition collisions.

## 💻 Technical Requirements

- **OS:** Windows 10 / 11 (x64 architecture preferred).
- **IDE:** Visual Studio 2022 or higher.
- **Compiler:** MSVC with C++14 standard or modern.
- **Linked Libraries:** `Iphlpapi.lib`, `Ws2_32.lib`, `Netapi32.lib`, `Advapi32.lib` (automatically linked via `#pragma comment`).

## 🔧 Installation & Build Instructions

1. Clone the repository:
   ```bash
   git clone https://github.com
   ```
2. Open the `.sln` file in **Visual Studio**.
3. Set the build configuration to **Build -> Configuration Manager -> x64 / Release**.
4. Press **Ctrl + Shift + B** to compile.
5. Run the auditor via **Ctrl + F5**.

## 📊 Sample Output (Forensic Report)

When option `4` is executed, the tool generates a clean, well-aligned `security report.txt` in the working directory:

```text
==================================================
         WINDOWS SECURITY AUDIT REPORT            
==================================================

 SYSTEM POLICY AUDIT (UAC)
    Result: SAFE
    Detail: User Account Control (UAC) is ENABLED.

 ACCESS CONTROL AUDIT (Local Administrators)
    Result: WARNING (Potential Over-Privileged Environment)
    Detail: Total 3 administrators detected via SID S-1-5-32-544.

 NETWORK VULNERABILITY AUDIT (Open Ports)
    [CRITICAL] Port 445 (SMB) is open on 0.0.0.0!
    [HIGH] 135 (RPC) is active

Table of ports:
 ip-addr: 0.0.0.0       port: 445   state: 2 (LISTEN)   pid: 4
 ip-addr: 127.0.0.1     port: 4709  state: 2 (LISTEN)   pid: 5532
...
```
