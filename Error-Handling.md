# Чего не должно быть в master

>try {
>// some code
>}
>catch(Exception ignore){}

Самый плохой из вариантов -- ошибка не обрабатывается вообще никак. Иногда такое допустимо, тогда в комментах внутри catch блока должно быть пояснение.

>try {
>// some code
>}

>catch(Exception error){
>  error.printStackTrace();
>}

Так нельзя делать по причинам:
- ошибка идет в stdout, который в боевых условиях часто отправляют в /dev/null
- ошибка не обрабатываются. из-за этого вылезают всякие NullPointerException, которые потом тяжело ловить.

# Как было бы круто

>catch(Exception error){

>  LOG.debug(error.getStackTrace());

>  LOG.error(error.getMessage());

>  error.printStackTrace();

>}

# Что делать

У нас 3 уровня:
- БД, throws _DbError_
- DAO, throws _DaoError_ -- это чисто обертка, сама по себе она никакой инфы не несет. лучше обрабатывать **error.getCause()**
- Service, throws _CustomerRequestError_

На каждом уровне должен быть (в каждом DAO/Service/etc) должен быть:
> private static Logger LOG = LogManager.getLogger(Class);

каждый try-catch должен быть обработан как написано выше.

# Как делать

- Работа ведется в ветке **ExceptionHandling**. Она должна и будет портить тесты, поэтому с master она мержится только когда всевозможные тесты будут поправлены (желательно при личном присутствии всех).
- От **ExceptionHandling** можно свободно ветвиться и мержить в нее.
