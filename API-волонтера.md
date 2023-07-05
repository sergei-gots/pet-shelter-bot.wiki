# Разработка API 
статус документа: сформирован

## Спецификация API 

API - это набор end point-ов, предоставляемый сотрудникам шелтера в приложении **pet-sheletr-bot**.
Сотрудник шелтера в терминах приложения именуется как **волонтёр**. <br>
В приложении существует по-меньшей мере два волонтёра: один работает с шелтером котов, второй - с шелтером собак.
Представленная спецификация - это набор end-point-ов для части приложения, работающего с котами.
Для работы с собаками, коровами, енотами и крокодилами набор end-point-ов будет аналогичным,
за исключением базового mapping-а: для котов mapping начинается с __'/cat'__, для собак - с __'/dog'__

API обеспечивает бизнес-логику, которая соответствует ответам на следующие на вопросы:
  - как животные будут попадать в БД? 
  - как назначается адоптер животным? 
  - как волонтёры смогут проверять отчёты? 

Комментарии (документация) оформляется через OpenAPI-аннотации

## /cats и /dogs 


### POST /add
```java
@ApiResponse(
    description="Добавляет кота в БД. Показывает сохраненные значения из БД и сообщает,
        что данные о коте сохранены или не сохранены."
)
@Parameter(description="Кот") Cat cat
```

### GET /list
__pageable__
```java
@ApiResponse(
    description="Распечатывает страницу из списка всех котов, то есть как находящихся в приюте, 
        так и адоптируемых или находящихся в адоптации"
)
@Parameter(description="номер страницы") int page
@Parameter(description="количество записей на странице") int size
```

### PUT /setAdopter
```java
@ApiResponse(
    description="Назначение кота адоптеру: 
    устанавливается значение полей кота Cats.adopter и Cats.adoptaitionDate"
)
@Parameter(description="идентификатор кота"))  long catId
@Parameter(description="идентификатор чата адоптера"") long adopterChatId
```

### PUT /prolongTrial14
```java
@ApiResponse(
    description="Продлевает пробный период адоптации  на 14 дней"
)
@Parameter(description="идентификатор кота"))  long catId
```

### PUT /prolongTrial30
```java
@ApiResponse(
    description="Продлевает пробный период адоптации  на 30 дней"
)
@Parameter(description="идентификатор кота"))  long catId
```

### PUT /cancelTrial
```java
@ApiResponse(
    description="Отменяет пробный период: это значит, что пробный период не пройден,
и животное возвращают в приют"
)
@Parameter(description="идентификатор кота"))  long catId
```
## /reports
API консоли по работе с ежедневными отчётами адоптеров

### /all
__pageable__
```java
@ApiResponse(
    description="Распечатывает все имеющиеся в базе данных отчёты пользователей."
)
@Parameter(description="номер страницы") int page
@Parameter(description="количество записей на странице") int size
```

### /today
__pageable__
```java
@ApiResponse(
    description="Распечатывает все отчёты пользователей, полученные сегодня до 21:00 местного времени."
)
@Parameter(description="номер страницы") int page
@Parameter(description="количество записей на странице") int size
```

### /cat
```java
@ApiResponse(
    description="Распечатывает в хронологическом порядке все отчёты по конкретному коту"
)
@Parameter(description="идентификатор кота"))  long catId
```

### /missed
```java
@ApiResponse(
    description="Возвращает животных на пробном периоде адоптации, 
        для которых адоптеры не прислали текущие отчёты своевременно"
)
```

### /tips
```java
@ApiResponse(
    description="Посылает пользователю обратную связь по заполнению отчёта в стандартной форме,
        если отчёт сформирован ненадлежащим образом"
)
@Parameter(description="идентификатор чата адоптера"") long adopterChatId
```









