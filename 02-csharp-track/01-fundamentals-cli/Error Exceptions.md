# C# İstisna İdarəetməsi Qısa Məlumat Kitabçası (OSEP)

Spesifik istisnalar əvvəl, ümumi `Exception` ən sonda yazılır. Sıra vacibdir, çünki bəzi istisnalar digərlərindən miras alır. Baza tip alt tipdən əvvəl tutularsa, kompilyator `CS0160` xətası verir.

> Qeyd: kodun içindəki `Console.WriteLine` mesajları İngilis dilində saxlanılıb (alət çıxışı üçün standart). İzahlar Azərbaycan dilindədir.

## Lazım olan `using` direktivləri

```csharp
using System;
using System.ComponentModel;           // Win32Exception
using System.IO;
using System.Net;                      // WebException
using System.Net.Http;                 // HttpRequestException
using System.Net.Sockets;              // SocketException, TcpClient
using System.Runtime.InteropServices;  // Marshal, DllImport
```

## Miras qaydaları (catch sırası)

| Əvvəl yazılmalı | Sonra yazılmalı | Səbəb |
|---|---|---|
| `FileNotFoundException`, `DirectoryNotFoundException` | `IOException` | Hər ikisi `IOException`-dan miras alır |
| `ArgumentNullException` | `ArgumentException` | Alt tipdir |
| `SocketException` | `Win32Exception` | `SocketException` `Win32Exception`-dan miras alır |
| `WebException` | `InvalidOperationException` | .NET Framework-də `WebException` ondan miras alır |

## Fayl sistemi

### FileNotFoundException
**Nə vaxt çıxır:** Göstərilən fayl yoxdur.
```csharp
catch (FileNotFoundException ex)
{
    Console.WriteLine("[-] File not found: " + ex.Message);
}
```

### DirectoryNotFoundException
**Nə vaxt çıxır:** Fayl yolundakı qovluq yoxdur (`FileNotFoundException` ilə eyni deyil).
```csharp
catch (DirectoryNotFoundException ex)
{
    Console.WriteLine("[-] Directory not found: " + ex.Message);
}
```

### UnauthorizedAccessException
**Nə vaxt çıxır:** Fayl və ya qovluğa giriş icazəsi yoxdur. İmtahan mühitində çox rast gəlinir.
```csharp
catch (UnauthorizedAccessException ex)
{
    Console.WriteLine("[-] No permission: " + ex.Message);
}
```

### IOException
**Nə vaxt çıxır:** Fayl başqa proses tərəfindən istifadə olunur (locked), disk xətası və s.
`FileNotFoundException` və `DirectoryNotFoundException`-dan **SONRA** yazılmalıdır.
```csharp
catch (IOException ex)
{
    Console.WriteLine("[-] I/O error (file may be in use): " + ex.Message);
}
```

## Şəbəkə

### SocketException
**Nə vaxt çıxır:** Port bağlıdır, host əlçatmazdır, bağlantı rədd edildi.
`Win32Exception`-dan **ƏVVƏL** yazılmalıdır.
```csharp
catch (SocketException ex)
{
    Console.WriteLine("[-] Connection error: " + ex.Message);
}
```

### WebException
**Nə vaxt çıxır:** `WebClient` və `HttpWebRequest` ilə HTTP sorğusu uğursuz olanda.
`InvalidOperationException`-dan **ƏVVƏL** yazılmalıdır.
```csharp
catch (WebException ex)
{
    Console.WriteLine("[-] Web error: " + ex.Message);
}
```

### HttpRequestException
**Nə vaxt çıxır:** `HttpClient` ilə sorğu uğursuz olanda (DNS xətası, bağlantı kəsildi və s.).
```csharp
catch (HttpRequestException ex)
{
    Console.WriteLine("[-] HTTP error: " + ex.Message);
}
```

### TimeoutException
**Nə vaxt çıxır:** Əməliyyat verilən vaxtda bitmədi.
```csharp
catch (TimeoutException ex)
{
    Console.WriteLine("[-] Operation timed out: " + ex.Message);
}
```

## Windows API / Interop

### Win32Exception
**Nə vaxt çıxır:** `Process.Start` kimi əməliyyatlarda və ya özünüz atdığınız Win32 xətalarında. `NativeErrorCode` Windows xəta kodunu verir.
```csharp
catch (Win32Exception ex)
{
    Console.WriteLine("[-] Win32 error (code " + ex.NativeErrorCode + "): " + ex.Message);
}
```

### DllNotFoundException
**Nə vaxt çıxır:** P/Invoke ilə çağırılan DLL tapılmadı.
```csharp
catch (DllNotFoundException ex)
{
    Console.WriteLine("[-] DLL not found: " + ex.Message);
}
```

### EntryPointNotFoundException
**Nə vaxt çıxır:** DLL tapıldı, amma içində göstərdiyiniz funksiya adı yoxdur.
```csharp
catch (EntryPointNotFoundException ex)
{
    Console.WriteLine("[-] Function not found in DLL: " + ex.Message);
}
```

### BadImageFormatException
**Nə vaxt çıxır:** x86 və x64 uyğunsuzluğu, yaxud yanlış və ya zədəli assembly yükləmək.
```csharp
catch (BadImageFormatException ex)
{
    Console.WriteLine("[-] x86/x64 mismatch or invalid assembly: " + ex.Message);
}
```

## Data və arqumentlər

### FormatException
**Nə vaxt çıxır:** Məsələn, `int.Parse("abc")` kimi yanlış formatlı mətni çevirəndə.
```csharp
catch (FormatException ex)
{
    Console.WriteLine("[-] Invalid format: " + ex.Message);
}
```

### OverflowException
**Nə vaxt çıxır:** Ədəd tipin həddini aşanda (`checked` kontekstdə və ya `Parse` zamanı).
```csharp
catch (OverflowException ex)
{
    Console.WriteLine("[-] Numeric overflow: " + ex.Message);
}
```

### ArgumentNullException
**Nə vaxt çıxır:** Metoda `null` verilməməli olan yerdə `null` verildi.
`ArgumentException`-dan **ƏVVƏL** yazılmalıdır.
```csharp
catch (ArgumentNullException ex)
{
    Console.WriteLine("[-] Null argument: " + ex.Message);
}
```

### ArgumentException
**Nə vaxt çıxır:** Arqumentin dəyəri yanlışdır.
```csharp
catch (ArgumentException ex)
{
    Console.WriteLine("[-] Invalid argument: " + ex.Message);
}
```

### IndexOutOfRangeException
**Nə vaxt çıxır:** Massivdə olmayan indeksə müraciət (`args[1]`, `byte[]` və s.).
```csharp
catch (IndexOutOfRangeException ex)
{
    Console.WriteLine("[-] Index out of range: " + ex.Message);
}
```

### NullReferenceException
**Nə vaxt çıxır:** `null` olan obyektin üzvünə müraciət (`s.Length`, `s` null ikən).
```csharp
catch (NullReferenceException ex)
{
    Console.WriteLine("[-] Null object reference: " + ex.Message);
}
```

### InvalidOperationException
**Nə vaxt çıxır:** Obyektin cari vəziyyəti həmin əməliyyata uyğun deyil.
```csharp
catch (InvalidOperationException ex)
{
    Console.WriteLine("[-] Invalid operation state: " + ex.Message);
}
```

## Ümumi xətalar

Həmişə **ən sonda** yazılır. Tip adını çap etmək tanımadığınız xətanı müəyyən etməyə kömək edir.
```csharp
catch (Exception ex) // at the very end, generic catch
{
    Console.WriteLine("[-] " + ex.GetType().Name + ": " + ex.Message);
}
```

## Tam zəncir (kopyala-yapışdır)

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

## İstisna filtri (`when`)

Eyni tipli istisnanı şərtə görə ayırmaq üçün, məsələn, fayl başqa proses tərəfindən istifadə olunanda:
```csharp
catch (IOException ex) when (ex.HResult == unchecked((int)0x80070020))
{
    Console.WriteLine("[-] File is being used by another process.");
}
```

## Win32 API xətaları (istisna yox, qaytarma kodu)

`OpenProcess` və `VirtualAlloc` kimi P/Invoke funksiyaları istisna atmır. Uğursuz olanda `0` və ya `IntPtr.Zero` qaytarır, ona görə `try/catch` xətanı görmür. Bunun əvəzinə `Marshal.GetLastWin32Error()` istifadə olunur. P/Invoke bəyanatında `SetLastError = true` olmalıdır.

```csharp
[DllImport("kernel32.dll", SetLastError = true)]
static extern IntPtr OpenProcess(uint access, bool inherit, int pid);

IntPtr h = OpenProcess(0x1F0FFF, false, pid);
if (h == IntPtr.Zero)
    Console.WriteLine("[-] Win32 error code: " + Marshal.GetLastWin32Error());
```

Uğursuz API çağırışını `Win32Exception`-a çevirən köməkçi metod. Beləliklə xəta yuxarıdakı `catch (Win32Exception ex)` blokuna düşür:

```csharp
static void ThrowIfWin32Failed(bool ok, string apiName)
{
    if (!ok)
        throw new Win32Exception(Marshal.GetLastWin32Error(), apiName + " failed");
}
```

## Sürətli test halları

Hər catch blokunun işlədiyini yoxlamaq üçün menyuya müvəqqəti əlavə edin (sonra silin):

```csharp
case "t1": throw new DirectoryNotFoundException("test");
case "t2": throw new TimeoutException("test");
case "t3": int[] arr = new int[2]; Console.WriteLine(arr[5]); break;
case "t4": string s = null; Console.WriteLine(s.Length); break;
case "t5": checked { int x = int.MaxValue; x++; } break;
```

## Strategiya

1. Yalnız fərqli reaksiya tələb edən istisnaları ayrıca tutun (məsələn, `UnauthorizedAccessException` olanda başqa yol sınamaq).
2. Qalan hər şeyi ümumi `catch (Exception ex)` tutsun.
3. Ümumi catch-də həmişə `ex.GetType().Name` çap edin ki, tanımadığınız xətanı müəyyən edə biləsiniz.
4. Win32 API çağırışlarında qaytarma dəyərini yoxlayın və `Marshal.GetLastWin32Error()` istifadə edin.
