# C# Exception Handling Cheat Sheet (OSEP)

Specific exceptions go first, the generic `Exception` goes last. Order matters because some exceptions inherit from others (the compiler raises `CS0160` if a base type is caught before its derived type).

## Required `using` Directives

```csharp
using System;
using System.ComponentModel;           // Win32Exception
using System.IO;
using System.Net;                      // WebException
using System.Net.Http;                 // HttpRequestException
using System.Net.Sockets;              // SocketException, TcpClient
using System.Runtime.InteropServices;  // Marshal, DllImport
```

## Inheritance Rules (Catch Order)

| Catch first | Catch after | Reason |
|---|---|---|
| `FileNotFoundException`, `DirectoryNotFoundException` | `IOException` | Both derive from `IOException` |
| `ArgumentNullException` | `ArgumentException` | Derived type |
| `SocketException` | `Win32Exception` | `SocketException` derives from `Win32Exception` |
| `WebException` | `InvalidOperationException` | In .NET Framework, `WebException` derives from it |

## File System

### FileNotFoundException
```csharp
catch (FileNotFoundException ex)
{
    Console.WriteLine("[-] File not found: " + ex.Message);
}
```

### DirectoryNotFoundException
```csharp
catch (DirectoryNotFoundException ex)
{
    Console.WriteLine("[-] Directory not found: " + ex.Message);
}
```

### UnauthorizedAccessException
```csharp
catch (UnauthorizedAccessException ex)
{
    Console.WriteLine("[-] No permission: " + ex.Message);
}
```

### IOException
Must come AFTER `FileNotFoundException` and `DirectoryNotFoundException`.
```csharp
catch (IOException ex)
{
    Console.WriteLine("[-] I/O error (file may be in use): " + ex.Message);
}
```

## Network

### SocketException
Must come BEFORE `Win32Exception`.
```csharp
catch (SocketException ex)
{
    Console.WriteLine("[-] Connection error: " + ex.Message);
}
```

### WebException
Must come BEFORE `InvalidOperationException`.
```csharp
catch (WebException ex)
{
    Console.WriteLine("[-] Web error: " + ex.Message);
}
```

### HttpRequestException
```csharp
catch (HttpRequestException ex)
{
    Console.WriteLine("[-] HTTP error: " + ex.Message);
}
```

### TimeoutException
```csharp
catch (TimeoutException ex)
{
    Console.WriteLine("[-] Operation timed out: " + ex.Message);
}
```

## Windows API / Interop

### Win32Exception
```csharp
catch (Win32Exception ex)
{
    Console.WriteLine("[-] Win32 error (code " + ex.NativeErrorCode + "): " + ex.Message);
}
```

### DllNotFoundException
```csharp
catch (DllNotFoundException ex)
{
    Console.WriteLine("[-] DLL not found: " + ex.Message);
}
```

### EntryPointNotFoundException
```csharp
catch (EntryPointNotFoundException ex)
{
    Console.WriteLine("[-] Function not found in DLL: " + ex.Message);
}
```

### BadImageFormatException
```csharp
catch (BadImageFormatException ex)
{
    Console.WriteLine("[-] x86/x64 mismatch or invalid assembly: " + ex.Message);
}
```

## Data and Arguments

### FormatException
```csharp
catch (FormatException ex)
{
    Console.WriteLine("[-] Invalid format: " + ex.Message);
}
```

### OverflowException
```csharp
catch (OverflowException ex)
{
    Console.WriteLine("[-] Numeric overflow: " + ex.Message);
}
```

### ArgumentNullException
Must come BEFORE `ArgumentException`.
```csharp
catch (ArgumentNullException ex)
{
    Console.WriteLine("[-] Null argument: " + ex.Message);
}
```

### ArgumentException
```csharp
catch (ArgumentException ex)
{
    Console.WriteLine("[-] Invalid argument: " + ex.Message);
}
```

### IndexOutOfRangeException
```csharp
catch (IndexOutOfRangeException ex)
{
    Console.WriteLine("[-] Index out of range: " + ex.Message);
}
```

### NullReferenceException
```csharp
catch (NullReferenceException ex)
{
    Console.WriteLine("[-] Null object reference: " + ex.Message);
}
```

### InvalidOperationException
```csharp
catch (InvalidOperationException ex)
{
    Console.WriteLine("[-] Invalid operation state: " + ex.Message);
}
```

## General Errors

Always last. Printing the type name makes unknown errors easy to identify.
```csharp
catch (Exception ex) // at the very end, generic catch
{
    Console.WriteLine("[-] " + ex.GetType().Name + ": " + ex.Message);
}
```

## Full Chain (Copy-Paste Ready)

```csharp
try
{
    // risky code
}
catch (FileNotFoundException ex)      { Console.WriteLine("[-] File not found: " + ex.Message); }
catch (DirectoryNotFoundException ex) { Console.WriteLine("[-] Directory not found: " + ex.Message); }
catch (UnauthorizedAccessException ex){ Console.WriteLine("[-] No permission: " + ex.Message); }
catch (IOException ex)                { Console.WriteLine("[-] I/O error: " + ex.Message); }
catch (SocketException ex)            { Console.WriteLine("[-] Connection error: " + ex.Message); }
catch (WebException ex)               { Console.WriteLine("[-] Web error: " + ex.Message); }
catch (HttpRequestException ex)       { Console.WriteLine("[-] HTTP error: " + ex.Message); }
catch (Win32Exception ex)             { Console.WriteLine("[-] Win32 error (code " + ex.NativeErrorCode + "): " + ex.Message); }
catch (TimeoutException ex)           { Console.WriteLine("[-] Timeout: " + ex.Message); }
catch (DllNotFoundException ex)       { Console.WriteLine("[-] DLL not found: " + ex.Message); }
catch (EntryPointNotFoundException ex){ Console.WriteLine("[-] Entry point not found: " + ex.Message); }
catch (BadImageFormatException ex)    { Console.WriteLine("[-] Bad image format: " + ex.Message); }
catch (FormatException ex)            { Console.WriteLine("[-] Invalid format: " + ex.Message); }
catch (OverflowException ex)          { Console.WriteLine("[-] Overflow: " + ex.Message); }
catch (ArgumentNullException ex)      { Console.WriteLine("[-] Null argument: " + ex.Message); }
catch (ArgumentException ex)          { Console.WriteLine("[-] Invalid argument: " + ex.Message); }
catch (IndexOutOfRangeException ex)   { Console.WriteLine("[-] Index out of range: " + ex.Message); }
catch (NullReferenceException ex)     { Console.WriteLine("[-] Null reference: " + ex.Message); }
catch (InvalidOperationException ex)  { Console.WriteLine("[-] Invalid operation: " + ex.Message); }
catch (Exception ex)                  { Console.WriteLine("[-] " + ex.GetType().Name + ": " + ex.Message); }
```

## Exception Filter (`when`)

Distinguish cases of the same exception type, for example a locked file:
```csharp
catch (IOException ex) when (ex.HResult == unchecked((int)0x80070020))
{
    Console.WriteLine("[-] File is being used by another process.");
}
```

## Win32 API Errors (Return Codes, Not Exceptions)

P/Invoke functions such as `OpenProcess` or `VirtualAlloc` do not throw. They return `0` / `IntPtr.Zero`, so `try/catch` will not see the failure. Use `Marshal.GetLastWin32Error()` and declare the import with `SetLastError = true`.

```csharp
[DllImport("kernel32.dll", SetLastError = true)]
static extern IntPtr OpenProcess(uint access, bool inherit, int pid);

IntPtr h = OpenProcess(0x1F0FFF, false, pid);
if (h == IntPtr.Zero)
    Console.WriteLine("[-] Win32 error code: " + Marshal.GetLastWin32Error());
```

Helper that converts a failed API call into a `Win32Exception`, so it lands in the `catch (Win32Exception ex)` block above:

```csharp
static void ThrowIfWin32Failed(bool ok, string apiName)
{
    if (!ok)
        throw new Win32Exception(Marshal.GetLastWin32Error(), apiName + " failed");
}
```

## Quick Test Cases

Temporary menu entries to verify each catch block works (remove afterwards):

```csharp
case "t1": throw new DirectoryNotFoundException("test");
case "t2": throw new TimeoutException("test");
case "t3": int[] arr = new int[2]; Console.WriteLine(arr[5]); break;
case "t4": string s = null; Console.WriteLine(s.Length); break;
case "t5": checked { int x = int.MaxValue; x++; } break;
```

## Strategy

1. Catch separately only the exceptions that need a different reaction (for example, try another path on `UnauthorizedAccessException`).
2. Let the generic `catch (Exception ex)` handle everything else.
3. Always print `ex.GetType().Name` in the generic catch to identify unknown errors.
4. For Win32 API calls, check return values and use `Marshal.GetLastWin32Error()`.
