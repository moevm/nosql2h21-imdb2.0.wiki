# **Модель данных нереляционной СУБД**
## **Диаграмма сущностей**
![](https://github.com/moevm/nosql2h21-imdb2.0/blob/main/wiki/charts/NOSQL_chart.jpeg)
## **Оценка объема**
### **Коллекция Workers**
* _id: ObjectId = 12b
* name: String L ~ 12  => v = 24b
* birthYear: String = 8b
* deathYear: String = 8b
* image: String L ~ 70 = 140b

Таким образом, в среднем для хранения одной сущности работника киноиндустрии требуется 192b

### **Коллекция Films**
* _id: ObjectId = 12b
* title: String L ~ 14  => v = 28b
* isAdult: Boolean = 1b
* releaseYear: String = 8b
* duration: Integer = 4b
* genres: Array<String> N ~ 3 L ~ 6 = 36b
* poster: String L ~ 70 = 140b

Таким образом, в среднем для хранения одной сущности фильма требуется 229b

### **Коллекция FilmsCrew**
* _id: ObjectId = 12b
* filmId: ObjectId = 12b
* workerId: ObjectId = 12b
* category: String L ~ 6 = 12b
* characters: String L ~ 12 = 24b

Таким образом, в среднем для хранения одной сущности фильма требуется 72b

Зависимость общего объема памяти, занимаемой коллекцией, вычисляется линейно от размера документа коллекции, умноженная его на число документов в ней.

## **Запросы**
* ### Получить информацию о фильме по его id
```typescript
db.filmsCollection.find_one({_id: <id>})
```

* ### Обновить информацию о фильме с id

```typescript

db.filmsCollection.updateOne(
{ _id: id},
{ $set: {
        title: <newTitle>,
        isAdult: <newIsAdult>,
        releaseYear: <newReleaseYear>,
        duration: <newDuration>,
        genres: <newGenres>,
        poster: <newPoster> 
        }
);
```

* ### Создание нового фильма

```typescript

db.filmsCollection.insertOne(
{
   title: <title>,
   isAdult: <isAdult>,
   releaseYear: <releaseYear>,
   duration: <duration>,
   genres: <genres>,
   poster: <poster> 
}
);
```

* ### Удаление фильма

```typescript

db.filmsCollection.deleteOne(
{ 
_id: <id>
}
);

db.filmsCrewCollection.deleteMany(
{
filmId: <id>
}
);
```


* ### Получить информацию о работнике киноиндустрии по его id
```typescript
db.workersCollection.find_one({_id: <id>})
```

* ### Обновить информацию о работнике киноиндустрии с id

```typescript

db.workersCollection.updateOne(
{ _id: id},
{ $set: {
        name: <newName>,
        birthYear: <newBirthYear>,
        deathYear: <newDeathYear>,
        image: <newImage> 
       }
);
```

* ### Создание нового работника киноиндустрии

```typescript

db.workersCollection.insertOne(
{
   name: <name>,
   birthYear: <birthYear>,
   deathYear: <deathYear>,
   image: <image> 
}
);
```

* ### Удаление работника киноиндустрии

```typescript

db.workersCollection.deleteOne(
{ 
_id: <id>
}
);

db.filmsCrewCollection.deleteMany(
{
workerId: <id>
}
);
```

* ### Поиск по фильмам и работникам киноиндустрии

```typescript

db.filmsCollection.find(
{
   title: { $regex: <query> }
}
);

db.workersCollection.find(
{
   name: { $regex: <query> }
}
);
```

* ### Получение уникальных жанров фильмов
```typescript

db.filmsCollection.find().distinct("genres")
```

* ### Получить все фильмы
```typescript

db.filmsCollection.find()
```

* ### Получить всех работников индустрии
```typescript

db.workersCollection.find()
```

* ## Пример хранения данных в БД 
![Коллекция Films](https://github.com/moevm/nosql2h21-imdb2.0/blob/main/wiki/data_examples/fiilms_example.png)
![Коллекция FilmsCrew](https://github.com/moevm/nosql2h21-imdb2.0/blob/main/wiki/data_examples/filmscrew_example.png)
![Коллекция Workers](https://github.com/moevm/nosql2h21-imdb2.0/blob/main/wiki/data_examples/workers_example.png)

# **Модель данных реляционной СУБД**
## **Диаграмма сущностей**
![](https://github.com/moevm/nosql2h21-imdb2.0/blob/main/wiki/charts/SQL_chart.jpeg)
## **Оценка объема**
### **Таблица Workers**
* _id: VARCHAR L ~ 9 = 9b
* name: VARCHAR L ~ 12  => v = 12b
* birthYear: VARCHAR = 4b
* deathYear: VARCHAR = 4b
* image: VARCHAR L ~ 70 = 70b

Таким образом, в среднем для хранения одной сущности работника киноиндустрии требуется 99b

### **Таблица Films**
* _id: VARCHAR L ~ 9 = 9b
* title: VARCHAR L ~ 14  => v = 14b
* isAdult: BIT = 1b
* releaseYear: VARCHAR = 4b
* duration: INT = 4b
* genres: VARCHAR N ~ 3 L ~ 6 = 20b
* poster: VARCHAR L ~ 70 = 70b

Таким образом, в среднем для хранения одной сущности фильма требуется 132b

### **Таблица FilmsCrew**
* filmId: VARCHAR L ~ 9 = 9b
* workerId: VARCHAR L ~ 9 = 9b
* category: VARCHAR L ~ 6 = 6b
* characters: VARCHAR L ~ 12 = 6b

Таким образом, в среднем для хранения одной сущности фильма требуется 30b

Зависимость общего объема памяти, занимаемой таблицей, вычисляется линейно.

## **Запросы**
* ### Получить информацию о фильме по его id
```sql
SELECT * FROM Films
WHERE _id = <id>;
```

* ### Обновить информацию о фильме с id

```sql
UPDATE Films SET
title = <newTitle>,
isAdult = <newIsAdult>,
releaseYear = <newReleaseYear>,
duration = <newDuration>,
genres = <newGenres>,
poster = <newPoster>
WHERE _id = <id>;
```

* ### Создание нового фильма

```sql
INSERT INTO Films (title, isAdult, releaseYear, duration, genres, poster)
VALUES (<title>, <isAdult>, <releaseYear>, <duration>, <genres>, <poster>);
```

* ### Удаление фильма

```sql
DELETE FROM Films WHERE _id = <id>;
```


* ### Получить информацию о работнике киноиндустрии по его id
```sql
SELECT * FROM Workers
WHERE _id = <id>;
```

* ### Обновить информацию о работнике киноиндустрии с id

```sql
UPDATE Workers SET
name= <newName>,
birthYear= <newBirthYear>,
deathYear= <newDeathYear>,
image= <newImage>,
WHERE _id = <id>;
```

* ### Создание нового работника киноиндустрии

```sql
INSERT INTO Workers(name, birthYear, deathYear, image)
VALUES (<name>, <birthYear>, <deathYear>, <image>);
```

* ### Удаление работника киноиндустрии

```sql
DELETE FROM Workers WHERE _id = <id>;
```

* ### Поиск по фильмам и работникам киноиндустрии
```sql
SELECT Films.id, Workers.id FROM Films, Workers
WHERE Films.title LIKE <query> OR Workers.name LIKE <query>;
```

* ### Получение уникальных жанров фильмов
```sql

SELECT DISTINCT genres FROM Films CROSS APPLY STRING_SPLIT(genres, " ");
```

* ### Получить все фильмы
```sql

SELECT * FROM Films;
```

* ### Получить всех работников индустрии
```sql

SELECT * FROM Workers;
```

# Сравнение моделей
В SQL модели задействуется меньше памяти, так как в SQL каждый символу строки типа VARCHAR занимает только 1 байт, в отличии от NoSQL. В SQL требуется меньше запросов для совершения операций удаления данных.
Это связано с тем, что связанные данные в SQL между таблицами изменяются в ходе одного запроса.

Вывод: SQL лучше, чем NoSQL.