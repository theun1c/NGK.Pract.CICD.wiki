# Поиск всех вхождений
``` csharp
public static int[] FindAllOccurrences(string source, string substring)  
```
Что делает:
Ищет все вхождения подстроки substring в строке source (с учетом регистра).

Возвращает:
Массив индексов (позиций) найденных подстрок. Если ничего не найдено — пустой массив.

Пример:
``` csharp
WorkWithStr.FindAllOccurrences("балкон", "б"); 
```

# Замена всех вхождений
``` csharp
public static string ReplaceAll(string source, string oldValue, string newValue, bool ignoreCase = false)  
```
Что делает:
Заменяет все oldValue на newValue в строке source.

Параметры:
ignoreCase — если true, регистр игнорируется.

Пример:
``` csharp
WorkWithStr.ReplaceAll("Привет, мир", "мир", "друг"); // "Привет, друг"  
```

# Переворот строки
``` csharp
public static string Reverse(string source)  
```
Что делает:
Переворачивает строку задом наперёд.

Пример:
``` csharp
WorkWithStr.Reverse("123"); // "321"  
```