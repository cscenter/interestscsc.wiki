краткий обзор

## Общее

### Поля
* `SCHEMA_PATH` и `SCHEMA_ENCODING` - путь и кодировка схемы БД
* `HOST`,`PORT`,`DB`,`USER`,`PASS` - параметры подключения
* `MAX_CONNECTIONS` - макс число соединений, одновременно выделяемых пулом
* `MAX_TRIES` - макс число попыток выполнения транзакции при некоторых типах ошибок транзакции
* `DROPDATA_PASS` - строка ключ, требуемая при сбросе БД
* `N_GRAM_TABLE_NAMES` - строка ключ, требуемая при сбросе БД
* `crawlerId` - внутренний id БД, связанный с текущим именем сессии объекта `DBConnector`

* `connectionPool` - пул соединений

### Общие методы
* `DBConnector(String crawlerName)` - конструктор. принимает на вход имя сессии. На это имя будут, например, резервироваться пользователи для успешной параллельной обработки. Некоторые изменения вносимые в БД в течение сессии с конкретным именем можно будет отследить постфактум.
* `int getCrawlerId(String crawlerName)` - если нужно, добавляет `crawlerName` в БД и сохраняет связанный с ним id для уменьшение числа запросов к БД в будущем.
* `Connection getConnection()` - Выдает соединение для использования в качестве контекстного объекта. 
Это метод, по большей части, для внутриклассового использования, доступный вовне скорее как крайний вариант для временной реализации функционала.  
**Важно:** Необходимо гарантированно вернуть соединение в пул, иначе через какое-то время может накопиться много "висячих" соединений, и получить новое будет невозможно.
Вернуть можно методом `void closeConnection(Connection connToClose)`, но лучше всего использовать конструкции try-with-resources, так даже `finally` писать не нужно. Например: `try (Connection conn = dbConnector.getConnection()) { //some work with connection }`
* `DBConnector dropInitDatabase(String newCrawlerName, String pass)` - Пересоздает базу из схемы, указанной в полях класса. Вы не хотите этого делать :)
* `ResultSet tryQueryTransaction(PreparedStatement statement, String tableName)` - внутренний метод выполнения транзакций, в том числе обрабатывающий исключения. Предназначен в первую очередь для запросов типа `SELECT`.
* `int tryUpdateTransaction(PreparedStatement statement, String currEntry, String tableName)` - аналогичный вышеописанному методу, предназначенный для запросов типа UPDATE и INSERT.


## Краулер

Для этой части методы показаны на конкретном примере цикла краулера


Создадим коннектор, добавим идентификатор своего краулера в БД
``` 
DBConnector db = new DBConnector("DBConnectorTestCrawling");
``` 

**Если это действительно требуется, сбрасываем базу. Не стоит это делать каждый раз.**
``` 
db.dropInitDatabase("DBConnectorTestCrawling", password); 
```

Соберем несколько стартовых имен пользователей в любой итерабельный контейнер
```
LinkedList<String> rawUsers = new LinkedList<>();
 ...
```

Добавим стартовые ники в БД
```
db.insertRawUsers(rawUsers);
```

Проверим, есть ли недообработанные пользователи ссвязанные с нашим сеансом краулера. Если такие есть, добавим их в очередь обработки.
```
LinkedList<String> usersToProceed = db.getUnfinishedRawUsers();
```

Возьмем из базы список зарезервированных для нас пользователей
```
usersToProceed.addAll(db.getReservedRawUsers());
```

Если недообработанных или ранее зарезервированных пользователей нет, зарезервируем несколько, чтобы никто больше их не обрабатывал, и возьмем их имена из базы.
```
if (usersToProceed.size() == 0) {
|   db.reserveRawUserForCrawler(5);
|   usersToProceed = db.getReservedRawUsers();
}
```

Запомним имеющиеся регионы. Их немного, не стоит каждый раз лезть за ними в БД.
```
HashSet<String> regions = new HashSet<>(db.getRegions());
```

Начнем по очереди обрабатывать пользователей из очереди
```
for (String username : usersToProceed) {
```

Собираем с LJ список ников друзей пользователя в итерабельныую коллекцию строк (имитация)
```
|	 LinkedList<String> friends = new LinkedList<>();
|    for (int i = 0; i < 5; ++i)
|    | friends.add("username" + new Random().nextInt(100));
```

Добавляем в БД список ников друзей пользователя
```
|   db.insertRawUsers(friends);
```

Собираем c LJ информацию о пользователе в объект класса User (имитация)
```
|   String[] r = new String[]{"RU", "other", null};
|   User user = new User(username, r[new Random().nextInt(3)],
|           Timestamp.valueOf("2015-09-17T13:09:03".replaceFirst("T", " ")),
|           Timestamp.valueOf("2015-09-17T13:09:03".replaceFirst("T", " ")),
|           Timestamp.valueOf("2015-09-17T13:09:03".replaceFirst("T", " ")), 
|						null, null
|   );
```

Если у пользователя есть регион, отсутсвующий в кэше, добавляем его
```
|   if (user.getRegion() != null && !regions.contains(user.getRegion())) {
|   |   db.insertRegion(user.getRegion());
|   |   regions.add(user.getRegion());
|   }
```

Добавляем информацию о пользователе в базу
```
|   db.insertUser(user);
```

Если регион нам не подходит (ПОСТАВИТЬ НУЖНОЕ УСЛОВИЕ) - пропускаем сбор постов
!!! Сейчас: если регион у пользовател есть, но не 'RU' - собираем только базовую инфу
```
|   if (user.getRegion() != null && !user.getRegion().equals("RU")) {
|   |
```

Отмечаем в базе, что вытчащили все доспупные посты
(т.к. посты этого пользователя нам не интересены)
```
|   |   db.updateUserFetched(username);
|   |   continue;
|   }
```

Собираем c LJ информацию о тэгах пользователя в итерабельныую коллекцию Tag (имитация)
```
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
```
|   db.insertTags(userTags, username);
```

Собираем c LJ информацию о постах пользователя в итерабельныую коллекцию Post (имитация)
```
|   ArrayList<Post> userPosts = new ArrayList<>();
|   for (int i = 0; i < 10; ++i) {
|   |   
```
Имитируем случайное кол-во тэгов из списка тэгов пользователя
```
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
```
|   db.insertPosts(userPosts);
```

Если уверены, что вытащили все выложенные на данный момент посты,
поставим обновим пользователю на fetched
```
|   db.updateUserFetched(username);
|
}
```

Проверим, что всех успешно обработали
```
if (db.getUnfinishedRawUsers().size() == 0)
|   System.out.println("One more cycle complete successfully");
```




## Нормализация

Извлекаем из БД несколько постов для последующей обработки
```
LinkedList<Post> unprocessedPosts = db.getPostsToNormalize(5);
```

По очереди обрабатываем посты
```
for (Post post : unprocessedPosts) {
```

Извлекаем юниграммы из поста
```
|  LinkedList<NGram> unigrams = new LinkedList<>();
|   for (int i = 0; i < 10; ++i)
```
В объект н-граммы входит её текст, сткрока позиций в посте и количество этих позиций
```
|   |   unigrams.add(new NGram("unigram" + i + new Random().nextInt(20), 
|   |           "1, 2, 10", 3));
```

Добавляем юниграммы в БД (список н-грамм, id поста (внутренний БД),
тип n-грамм, [1..3] , где 1 - unigram, 2 - digram, 3 - trigram.
```
|   db.insertNGrams(unigrams, post.getId(), 1);
```

Повторяем то же для диграмм и триграмм
```
|   ...
```

Помечаем пост обработанным (не для каждого могут найтись н-граммы)
```
|   db.updatePostNormalized(post.getId());
```


## Классификатор

здесь приведены некоторые методы, которые могут оказаться полезными при работе с классификатором. 

* Извлекаем из БД количество n-грамм для конкретного поста и n = 1
```
int nGramNum = db.getNGramCount(postId, 1);
```

* Извлекаем из БД количество постов
```
int postNum = db.getPostCount();
```

* Извлекаем из БД количество нормализованных постов
```
int postNormalizedNum = db.getPostNormalizedCount();
```


* Извлекаем из БД список всех н-грамм
```
LinkedList<String> allNGramNames = db.getAllNGramNames();
```

* Извлекаем из БД список всех н-грамм для конкретного поста
```
allNGramNames = db.getAllNGramNames(postId);
```


* Извлекаем из БД список всех тегов
```
LinkedList<String> allTagNames = db.getAllTagNames();
```

* Извлекаем из БД список всех тегов для конкретного userLJ
```
String userLJNick = "username0";
allTagNames = db.getAllTagNames(userLJNick);
```

* Извлекаем из БД список всех тегов для конкретного поста
```
allTagNames = db.getAllTagNames(postId);
```


* Извлекаем из БД количество слов в конкретном посте
```
int postLength = db.getPostLength(postId);
```

* Извлекаем из БД количество уникальных слов в конкретном посте
```
int postUniqueWordCount = db.getPostUniqueWordCount(postId);
```
