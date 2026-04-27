# Лабораторная работа №31-32. Введение в SQLite и Entity Framework Core

## Студент

**ФИО:** МОрозова О. С.

**Группа:** ИСП-231

## Описание работы

Цель работы:

- Понять, что такое база данных и зачем она нужна в веб-приложении;
- Познакомиться с SQLite — лёгкой встраиваемой базой данных;
- Подключить Entity Framework Core к проекту ASP.NET Core;
- Создать первую миграцию и таблицу через Code First подход;
- Научиться выполнять базовые операции с БД через C# (LINQ);
- Сравнить SQL-запросы и LINQ — увидеть знакомую логику в новом контексте.

## Полезные команды dotnet ef

`dotnet ef` — консольный инструмент для создания миграций.

- Для его установки глобально (один раз): `dotnet tool install --global dotnet-ef`
- Или обновить: `dotnet tool update --global dotnet-ef`
- Проверка установки: `dotnet ef --version`
- Создать миграцию: `dotnet ef migration add <Name>`
- Применить все неприменённые миграции: `dotnet ef database update`
- Удалить последнюю неприменённую миграцию: `dotnet ef migrations remove`
- Показать список миграции: `dotnet ef migrations list`

## Структура проекта Lab31-32_EFCore

- img
  - gitPushLab31-32_Morozova.png
  - step4_migrationLab31_Morozova.png
  - step5_crudLab31-32_Morozova.png
  - step6_linqLab32_Morozova.png
  - step7_migrationLab32_Morozova.png
  - step8_sqlLogsLab32_Morozova.png
- TaskDb
  - bin
  - Controllers
    - TasksController.cs
  - Data
    - AppDbContext.cs
  - Migrations
  - Models
    - TaskDtos.cs
    - TaskItem.cs
  - Properties
  - .gitignore
  - appsettings.Development.json
  - appsettings.json
  - Program.cs
  - TaskDb.csproj
  - taskdb.db
  - TaskDb.http
- .editorconfig
- Lab31-32_EFCore.sln
- README.md

## Список всех реализованных маршрутов

| Метод  | Маршрут                  |
| ------ | ------------------------ |
| GET    | /api/Tasks               |
| POST   | /api/Tasks               |
| GET    | /api/Tasks/{id}          |
| PUT    | /api/Tasks/{id}          |
| PATCH  | /api/Tasks/{id}/complete |
| GET    | /api/Tasks/search        |
| GET    | /api/Tasks/stats         |
| GET    | /api/Tasks/paged         |
| GET    | /api/Tasks/overdue       |
| PATCH  | /api/Tasks/complete-all  |
| DELETE | /api/Tasks/completed     |

## Применённых миграций

| Название           |
| ------------------ |
| `InitialCreate`    |
| `AddDueDateToTask` |

## Сравнительная таблица LINQ vs SQL

| Концепция          | Хранение в памяти        | EF Core + SQLite                           |
| ------------------ | ------------------------ | ------------------------------------------ |
| Хранение данных    | static List<T> в RAM     | Файл .db на диске                          |
| После перезапуска  | Данные пропадают         | Данные сохраняются                         |
| Поиск по условию   | LINQ to Objects          | LINQ to Entities → SQL                     |
| Создание структуры | Не нужно                 | Миграции (dotnet ef)                       |
| Начальные данные   | Хардкод в коде           | HasData() в миграции                       |
| Получение данных   | list.FirstOrDefault(...) | await db.Table.FindAsync(id)               |
| Добавление         | list.Add(item)           | db.Table.Add(item) + SaveChangesAsync()    |
| Удаление           | list.Remove(item)        | db.Table.Remove(item) + SaveChangesAsync() |
| Масштабируемость   | Ограничена RAM           | Гигабайты данных                           |
| Транзакции         | Нет                      | Встроены в EF Core                         |

## Главные выводы

1. EF Core — это переводчик между C# и SQL. Вы пишете LINQ, он пишет SQL.
2. Миграции — это система контроля версий для структуры БД. Так же, как Git для
   кода.
3. Code First удобнее, чем писать SQL вручную: изменил класс → создал миграцию
   → база обновлена.
4. SaveChangesAsync() — ключевой момент. До него все изменения живут только в
   памяти.
5. async/await при работе с БД — это не опционально, а стандарт. Блокировать поток
   на время ожидания БД — плохая практика.
