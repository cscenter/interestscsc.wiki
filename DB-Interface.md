## Общее

Базовый класс `DBConnector` содержит все методы на чтение из базы, методы для записи в БД новых данных содержат в себе его наследники - `DBConnectorToCrawler` и `DBConnectorToNormalizer`.
Соответственно, конструктор базового класса требует на вход только указание нужной БД. В этом качестве выступает один из объектов встроенного перечислимого типа - `DBConnector.DataBase`.
Сейчас DataBase содержит информацию о трех БД:
* `DBConnector.DataBase.MAIN` - наша главная БД на сервере
* `DBConnector.DataBase.TEST` - наша тестовая БД на сервере (на момент написания недоступна)
* `DBConnector.DataBase.LOCAL` - база на localhost, т.е. непосредственно на вашей машине. Для успешного подключения на локалхосте должна быть создана база `interests`, доступная на порту `5432`, иметь пользователя `interests` и пароль `12345`. Пользователь должен обладать соответствующими правами для работы с этой БД. 
Если это будет нужно, я напишу инструкцию по созданию такой базы, но, думаю, мы скоро наладим работу с `DBConnector.DataBase.TEST` и необходимость в локальной практически отпадет.


### Поля

#### Базовый класс:
* `String SCHEMA_PATH` и `SCHEMA_ENCODING` - путь и кодировка схемы БД
* `String DROPDATA_PASS` - строка ключ, требуемая при сбросе БД
* `DataBase dataBase` - объект перечислимого типа, содержащий параметры подключения

#### Классы-наследники:
* `crawlerId` (`DBConnectorToCrawler`) или `normalizerId` (`DBConnectorToNormalizer`) - внутренние id БД, связанные с текущим именем сессии объекта, которое в свою очередь указывается при создании экземпляра одного из этих классов.

### Методы DBConnector
* `DBConnector dropInitDatabase(DataBase dataBase, String pass)` - Пересоздает указанную базу из схемы, указанной в полях класса. Статический метод. 
Пример вызова (сброс и инициализация тестовой базы) :
```java
DBConnector.dropInitDatabase(DBConnector.DataBase.TEST, "password_here");
```

* `DBConnector(DataBase dataBase)` - конструктор коннектора на чтение. Принимает на вход объект перечислимого типа DataBase (см. выше). 
* `Connection getConnection()` - Выдает соединение для использования в качестве контекстного объекта. 
Это метод, по большей части, для внутриклассового использования, доступный извне скорее как крайний вариант для временной реализации отсутствующего в классе функционала.  
**Важно:** Необходимо гарантированно вернуть соединение в пул, иначе через какое-то время может накопиться много "висячих" соединений, и получить новое будет невозможно.
Вернуть можно методом `void closeConnection(Connection connToClose)`, но лучше всего использовать конструкции try-with-resources, так даже `finally` писать не нужно. Например: `try (Connection conn = dbConnector.getConnection()) { //some work with connection }`
* `ResultSet tryQueryTransaction(PreparedStatement statement, String tableName)` - внутренний метод выполнения транзакций, в том числе обрабатывающий исключения. Предназначен в первую очередь для запросов типа `SELECT`.
* `int tryUpdateTransaction(PreparedStatement statement, String currEntry, String tableName)` - аналогичный вышеописанному методу, предназначенный для запросов типа UPDATE и INSERT.


## Краулер

_Для этой части методы показаны на конкретном примере цикла краулера_

Выберем интересующую нас БД
```java
DBConnector.DataBase dbName = DBConnector.DataBase.LOCAL;
```

**Если это действительно требуется, сбрасываем базу. Не стоит это делать каждый раз.**
```java
DBConnector.dropInitDatabase(dbName, "password_here");
```

 Создаем коннектор с правами краулера, добавляем идентификатор своей машины в БД
```java 
DBConnectorToCrawler db = new DBConnectorToCrawler(dbName, "DBConnectorTestCrawling");
``` 

Соберем несколько стартовых имен пользователей в любой итерабельный контейнер
```java 
LinkedList<String> rawUsers = new LinkedList<>();
 ...
```

Добавим стартовые ники в БД
```java 
db.insertRawUsers(rawUsers);
```

Проверим, есть ли недообработанные пользователи связанные с нашим сеансом краулера. Если такие есть, добавим их в очередь обработки.
```java 
LinkedList<String> usersToProceed = db.getUnfinishedRawUsers();
```

Возьмем из базы список зарезервированных для нас пользователей
```java 
usersToProceed.addAll(db.getReservedRawUsers());
```

Если недообработанных или ранее зарезервированных пользователей нет, зарезервируем несколько, чтобы никто больше их не обрабатывал, и возьмем их имена из базы.
```java 
if (usersToProceed.size() == 0) {
|   db.reserveRawUserForCrawler(5);
|   usersToProceed = db.getReservedRawUsers();
}
```

Запомним имеющиеся регионы. Их немного, не стоит каждый раз лезть за ними в БД.
```java 
HashSet<String> regions = new HashSet<>(db.getRegions());
```

Начнем по очереди обрабатывать пользователей из очереди
```java 
for (String username : usersToProceed) {
```

Собираем с LJ список ников друзей пользователя в итерабельныую коллекцию строк (имитация)
```java 
|	 LinkedList<String> friends = new LinkedList<>();
|    for (int i = 0; i < 5; ++i)
|    | friends.add("username" + new Random().nextInt(100));
```

Добавляем в БД список ников друзей пользователя
```java 
|   db.insertRawUsers(friends);
```

Собираем c LJ информацию о пользователе в объект класса User (имитация)
```java 
|   String[] r = new String[]{"RU", "other", null};
|   User user = new User(username, r[new Random().nextInt(3)],
|           Timestamp.valueOf("2015-09-17T13:09:03".replaceFirst("T", " ")),
|           Timestamp.valueOf("2015-09-17T13:09:03".replaceFirst("T", " ")),
|           Timestamp.valueOf("2015-09-17T13:09:03".replaceFirst("T", " ")), 
|						null, null
|   );
```

Если у пользователя есть регион, отсутствующий в кэше, добавляем его
```java 
|   if (user.getRegion() != null && !regions.contains(user.getRegion())) {
|   |   db.insertRegion(user.getRegion());
|   |   regions.add(user.getRegion());
|   }
```

Добавляем информацию о пользователе в базу
```java 
|   db.insertUser(user);
```

Если регион нам не подходит (ПОСТАВИТЬ НУЖНОЕ УСЛОВИЕ) - пропускаем сбор постов
!!! Сейчас: если регион у пользователя есть, но не 'RU' - собираем только базовую инфу
```java 
|   if (user.getRegion() != null && !user.getRegion().equals("RU")) {
|   |
```

Отмечаем в базе, что вытащили все доступные посты
(т.к. посты этого пользователя нам не интересны)
```java 
|   |   db.updateUserFetched(username);
|   |   continue;
|   }
```

Собираем c LJ информацию о тэгах пользователя в итерабельныую коллекцию Tag (имитация)
```java 
|   ArrayList<Tag> userTags = new ArrayList<>();
|   if (new Random().nextInt(2) > 0)
|   |   for (int i = 0; i < 10; ++i) //имитация удачно собранной статистики
|   |   |   userTags.add(new Tag("tagname" + new Random().nextInt(100), 
|   |   |           new Random().nextInt(100)));
|   else
|   |   for (int i = 0; i < 10; ++i) //имитация не собранной статистики
|   |   |   userTags.add(new Tag("tagname" + new Random().nextInt(100), null));
```

Добавляем в базу тэги и статистику их использования данным пользователем
```java 
|   db.insertTags(userTags, username);
```

Собираем c LJ информацию о постах пользователя в итерабельныую коллекцию Post (имитация)
```java 
|   ArrayList<Post> userPosts = new ArrayList<>();
|   for (int i = 0; i < 10; ++i) {
|   |   
```

Имитируем случайное кол-во тэгов из списка тэгов пользователя
```java 
|   |   List<String> postTags = new LinkedList<>();
|   |   for (int j = new Random().nextInt(10); j > 0; --j)
|   |   |   postTags.add(userTags.get(
|   |   |           new Random().nextInt(userTags.size())).getName());
|   |   userPosts.add(new Post(
|   |           "SomeTitle",
|   |           "SomeText",
|   |           username,
|   |           Timestamp.valueOf("2015-10-19 08:11:41"),
|   |           i + new Random().nextInt(10000) * 10,
|   |           20,
|   |           postTags
|   |   ));
|   }
```

Добавим в базу посты пользователя и их связь с тэгами
```java 
|   db.insertPosts(userPosts);
```

Если уверены, что вытащили все выложенные на данный момент посты,
поставим обновим пользователю на fetched
```java 
|   db.updateUserFetched(username);
|
}
```

Проверим, что всех успешно обработали
```java 
if (db.getUnfinishedRawUsers().size() == 0)
|   System.out.println("One more cycle complete successfully");
```




## Нормализация


Создаем коннектор к интересующей нас базе с правами нормализатора, добавляем идентификатор своей машины в БД
```java
DBConnectorToNormalizer db = new DBConnectorToNormalizer(DBConnector.DataBase.LOCAL,"DBConnectorTestNormalization");
```

Берем из базы список зарезервированных для нас постов
```java
LinkedList<Post> unprocessedPosts = db.getReservedPosts();
```

Если недообработанных или ранее зарезервированных постов нет ..
```java
if (unprocessedPosts.size() == 0) {
```

.. резервируем несколько постов в БД, чтобы никто больше их не обрабатывал, ..
```java
|    db.reservePostForNormalizer(5);
```

.. и берем их id, названия и тексты из базы
```java
|    unprocessedPosts = db.getReservedPosts();
}
```

По очереди обрабатываем посты
```java 
for (Post post : unprocessedPosts) {
```

Извлекаем юниграммы из поста
```java 
|  LinkedList<NGram> unigrams = new LinkedList<>();
|   for (int i = 0; i < 10; ++i)
```

В объект н-граммы входит её текст, строка позиций в посте и количество этих позиций
```java 
|   |   unigrams.add(new NGram("unigram" + i + new Random().nextInt(20), 
|   |           "1, 2, 10", 3));
```

Добавляем юниграммы в БД (список н-грамм, id поста (внутренний БД),
тип n-грамм
```java 
|   db.insertNGrams(unigrams, post.getId(), DBConnector.NGramType.UNIGRAM);
```

Повторяем то же для диграмм и триграмм
```java 
|   ...
```

Помечаем пост обработанным (не для каждого могут найтись н-граммы)
```java 
|   db.updatePostNormalized(post.getId());
```


## Классификатор

_здесь приведены некоторые методы, которые могут оказаться полезными при работе с классификатором_

* Создаем коннектор без прав записи в базу
```java 
DBConnector db = new DBConnector(dbName);
```

* Извлекаем из БД количество, например диграм, для конкретного поста
```java 
int nGramNum = db.getNGramCount(postId, DBConnector.NGramType.DIGRAM);
```

* Извлекаем из БД количество постов
```java 
int postNum = db.getPostCount();
```

* Извлекаем из БД количество нормализованных постов
```java 
int postNormalizedNum = db.getPostNormalizedCount();
```


* Извлекаем из БД список всех н-грамм
```java 
LinkedList<String> allNGramNames = db.getAllNGramNames();
```

* Извлекаем из БД список всех н-грамм для конкретного поста
```java 
allNGramNames = db.getAllNGramNames(postId);
```


* Извлекаем из БД список всех тегов
```java 
LinkedList<String> allTagNames = db.getAllTagNames();
```

* Извлекаем из БД список всех тегов для конкретного userLJ
```java 
String userLJNick = "username0";
allTagNames = db.getAllTagNames(userLJNick);
```

* Извлекаем из БД список всех тегов для конкретного поста
```java 
allTagNames = db.getAllTagNames(postId);
```


* Извлекаем из БД количество слов в конкретном посте
```java 
int postLength = db.getPostLength(postId);
```

* Извлекаем из БД количество уникальных слов в конкретном посте
```java 
int postUniqueWordCount = db.getPostUniqueWordCount(postId);
```