# Описание методов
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