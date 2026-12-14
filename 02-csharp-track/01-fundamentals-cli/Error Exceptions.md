### FileNotFound
```csharp
catch (FileNotFoundException ex) 
{ 
Console.WriteLine("[-] File not found: " + ex.Message); 
}
```

### UnauthorizedAccessException
```csharp
catch (UnauthorizedAccessException ex) 
{ 
Console.WriteLine("[-] No permission: " + ex.Message); 
}
```

### SocketException
```csharp
catch (SocketException ex) 
{ 
Console.WriteLine("[-] Connection error: " + ex.Message); 
}
```

### FormatException
```csharp
catch (FormatException ex) 
{ 
Console.WriteLine("[-] Invalid format: " + ex.Message); 
}
```

### General Errors
```csharp
catch (Exception ex) // at the very end, generic catch 
{ 
Console.WriteLine("[-] Error: " + ex.Message); 
}
```
