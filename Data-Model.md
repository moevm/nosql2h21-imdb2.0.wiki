# **Модель данных нереляционной СУБД**
## **Диаграмма сущностей**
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

* ### Обновить информацию о фильме с filmId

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

* ### Поиск по фильмам или работникам киноиндустрии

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