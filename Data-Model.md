# **Модель данных нереляционной СУБД**
## **Диаграмма сущностей**
## **Оценка объема**
### **Коллекция Workers**
* _id: Int64 = 8b
* workerId: String = 18b
* name: String L ~ 12  => v = 24b
* birthYear: String = 8b
* deathYear: String = 8b
* image: String L ~ 70 = 140b

Таким образом, в среднем для хранения одной сущности работника киноиндустрии требуется 180b

### **Коллекция Films**
* _id: Int64 = 8b
* filmId: String = 18b
* title: String L ~ 14  => v = 28b
* isAdult: Boolean = 1b
* releaseYear: String = 8b
* duration: Integer = 4b
* genres: Array<String> N ~ 3 L ~ 6 = 36b
* poster: String L ~ 70 = 140b

Таким образом, в среднем для хранения одной сущности фильма требуется 243b

### **Коллекция FilmsCrew**
* _id: Int64 = 8b
* filmId: String = 18b
* workerId: String = 18b
* category: String L ~ 6 = 12b
* characters: String L ~ 12 = 24b

Таким образом, в среднем для хранения одной сущности фильма требуется 70b