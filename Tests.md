# Перейти в папку проекта
``` csharp
cd NGK.Pract.CICD
```
# Запустить все тесты
``` csharp
dotnet test NGK.Pract.CICD.Tests
```
# Запустить конкретный тестовый класс
``` csharp
dotnet test --filter "FullyQualifiedName~NGK.Pract.CICD.Tests.WorkWithStrTests"
```