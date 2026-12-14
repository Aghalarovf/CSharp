### FileNotFound
```csharp
catch (FileNotFoundException ex)
                {
                    Console.WriteLine("[-] Fayl tapılmadı: " + ex.Message);
                }
```

### UnauthorizedAccessException
```csharp
catch (UnauthorizedAccessException ex)
                {
                    Console.WriteLine("[-] İcazə yoxdur: " + ex.Message);
                }
```

### SocketException
```csharp
catch (SocketException ex)
                {
                    Console.WriteLine("[-] Bağlantı xətası: " + ex.Message);
                }
```

### FormatException
```csharp
catch (FormatException ex)
                {
                    Console.WriteLine("[-] Yanlış format: " + ex.Message);
                }
```

### General Errors
```csharp
catch (Exception ex) // ən sonda, ümumi tutucu
                {
                    Console.WriteLine("[-] Xəta: " + ex.Message);
                }
```
