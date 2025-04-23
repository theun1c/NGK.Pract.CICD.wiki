# Перейти в папку проекта
cd NGK.Pract.CICD

# Запустить все тесты
dotnet test NGK.Pract.CICD.Tests

# Запустить конкретный тестовый класс
dotnet test --filter "FullyQualifiedName~NGK.Pract.CICD.Tests.WorkWithStrTests"