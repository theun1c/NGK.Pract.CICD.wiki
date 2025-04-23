# Методы библиотеки
**Метод для поиска всех подстрок в введенной строке**
``` csharp
public static int[] FindAllOccurrences(string source, string substring)
{
    if (string.IsNullOrEmpty(source) || string.IsNullOrEmpty(substring))
        return new int[0];

    var indices = new List<int>();
    int index = 0;

    while ((index = source.IndexOf(substring, index)) != -1)
    {
        indices.Add(index);
        index += substring.Length;
    }

    return indices.ToArray();
}
```

**Метод для замены всех вхождений подстроки в строке**
``` csharp
public static string ReplaceAll(string source, string oldValue, string newValue, bool ignoreCase = false)
{
    if (string.IsNullOrEmpty(source) || string.IsNullOrEmpty(oldValue))
        return source;

    return source.Replace(oldValue, newValue, ignoreCase ? StringComparison.OrdinalIgnoreCase : StringComparison.Ordinal);
}
```

**Метод для переворачивания строки**
``` csharp
 public static string Reverse(string source)
 {
     if (string.IsNullOrEmpty(source))
         return source;

     char[] charArray = source.ToCharArray();
     Array.Reverse(charArray);
     return new string(charArray);
 }
```
