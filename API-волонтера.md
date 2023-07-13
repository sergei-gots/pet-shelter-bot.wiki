# Разработка API 
статус документа: отредактирован 13.07. Открыт для обсуждения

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


## @RequestMapping: /cat-shelter, /dog-shelter, /pet


### POST /cat-shelter/add
### POST /dog-shelter/add
```java
@ApiResponse(
    description="Добавляет кота в кошачий шелтер/собаку в собачий шелтер. Показывает сохраненные значения из БД и сообщает,
        что данные о животном сохранены или не сохранены."
)
@Parameter(description="Животное к добавлению") Pet pet
```

### GET /cat-shelter/list
### GET /dog-shelter/list
__pageable__
```java
@ApiResponse(
    description="Распечатывает страницу из списка всех котов, то есть как находящихся в приюте, 
        так и адоптируемых или находящихся в адоптации. Поиск в методах осуществляется по shelter_id"
)

@Parameter(description="номер страницы") int page
@Parameter(description="количество записей на странице") int size
```

### PUT /pet/setAdopter
```java
@ApiResponse(
    description="Назначение животному адоптера: 
    устанавливается значение полей кота Pet.adopter и Pet.adoptaitionDate"
)
@Parameter(description="идентификатор животного"))  Long petId
@Parameter(description="идентификатор чата адоптера"") Long adopterChatId
```

### PUT /pet/prolongTrial14
```java
@ApiResponse(
    description="Продлевает пробный период адоптации  на 14 дней"
)
@Parameter(description="идентификатор животного"))  long pet_Id
```


### PUT /pet/prolongTrial30
```java
@ApiResponse(
    description="Продлевает пробный период адоптации  на 30 дней"
)
@Parameter(description="идентификатор животного"))  long petId
```



### PUT /pet/cancelTrial
```java
@ApiResponse(
    description="Отменяет пробный период: это значит, что пробный период не пройден,
и животное возвращают в приют"
)
@Parameter(description="идентификатор кота"))  long catId
```

## /cat-shelter/reports
## /dog-shelter/reports
API консоли по работе с ежедневными отчётами адоптеров



### /cat-shelter/reports/all
### /dog-shelter/reports/all

__pageable__
```java
@ApiResponse(
    description="Распечатывает все имеющиеся в базе данных отчёты пользователей, сортированные по дате."
)
@Parameter(description="номер страницы") int page
@Parameter(description="количество записей на странице") int size
```

### /cat-shelter/reports/to-review
### /dog-shelter/reports/to-review
__pageable__
```java
@ApiResponse(
    description="Распечатывает все отчёты пользователей, требующие проверки."
)
@Parameter(description="номер страницы") int page
@Parameter(description="количество записей на странице") int size
```

### /cat-shelter/reports/{pet_id}
### /dog-shelter/reports/{pet_id}

```java
@ApiResponse(
    description="Распечатывает в хронологическом порядке все отчёты по конкретному животному"
)
@Parameter(description="идентификатор животного"))  Long petId
```

### /cat-shelter/overdue-reports/
### /dog-shelter/overdue-reports/
```java
@ApiResponse(
    description="Возвращает животных на пробном периоде адоптации, 
        для которых адоптеры не прислали текущие отчёты своевременно"
)
```

### /cat-shelter/reports/
### /dog-shelter/reports/
```java
@PutMapping
@ApiResponse(
    description="Обновляет страницу отчётов в базе данных. Предполагается, что
посылаемые отчёты могут иметь обновление в полях Report.checked и Report.approved. 
При этом если approved == false, то пользователю отсылается сообщение с рекомендацией
заполнять отчёты более полно"
)
@RequestBody(description="список верифицированных отчётов") Collection <Reports> reportsPage
```


### /cat-shelter/volunteers/
### /dog-shelter/volunteers/
```java
@GetMapping
@ApiResponse(
    description="Возвращает список всех волонтёров шелтера"
    @RequestBody(description="волонтёр к добавлению") Volunteer volunteer
)
```

### /cat-shelter/volunteers/
### /dog-shelter/volunteers/
```java
@PostMapping
@ApiResponse(
    description="Добавляет волонтёра в список волонтёров шелтера"
@RequestBody(description="список верифицированных отчётов") Collection <Reports>
)
```

### /cat-shelter/volunteers/
### /dog-shelter/volunteers/
```java
@DeleteMapping
@ApiResponse(
    description="Удаляет волонтёра из списка волонтёров шелтера"
@Parameter(description="идентификатор волонтёра"))  Long chatId
)
```







