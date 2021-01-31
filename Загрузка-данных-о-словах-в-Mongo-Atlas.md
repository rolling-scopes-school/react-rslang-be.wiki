1. Загрузите файл "words.json":  
    * [перейдите по ссылке](https://raw.githubusercontent.com/rolling-scopes-school/-LearnWords-react/main/words/words.json)
    * Нажмите правую кнопку мыши и выберите пункт "Сохранить как" 

2. Для загрузки данных в нашу облачную базу данных нам понидобится приложение "MongoDB Compass".

3. Перейдите на [страницу загрузки приложения](https://www.mongodb.com/try/download/compass).

4. Выберите версию для вашей ОС, загрузите установочный файл и выполните установку (Обратите внимание, что приложение поддерживает только 64-х битные системы). [Более подробное описание процесса установки вы можете найти в документации к Compass](https://docs.mongodb.com/compass/master/install):  
![compass download](screens/compass-download.png)

5. После установки запустите приложение и подключитесь к своему кластеру Atlas введя строку подключения к вашему кластеру в соответствующее поле:  
![compass connect](screens/compass-connect.png)

6. В базе "learnwords" вы увидите автоматически сгенерированные приложением коллекции.  
    * Добавьте к ним коллекцию под названием "words" нажав на символ "+" справа от названия базы:  
    ![add collection](screens/compass-add-collection.png)  
    * Задайте имя коллекции "words" и нажмите "CREATE COLLECTION"
    ![create collection](screens/compass-create-collection.png)

7. Перейдите в коллекцию words, нажмите "Import Data", выберите путь к файлу и формат файла JSON:
![upload file](screens/compass-upload.png)

8. Нажмите "IMPORT", дождитесь окончания загрузки, по окончанию нажмите "DONE".

9. Перейдите на  `<yourApp>.herokuapp.com/doc` и проверьте наличие данных выполнив запрос к эндпойнту `/words` с помощью Swagger:
    * Разверните вкладку "/words":  
    ![swagger tab](screens/swagger-words.png)
    * Нажмите "Try it out"
    * Затем выполните запрос нажав появившуюся кнопку "Execute":  
    ![execute](screens/swagger-execute.png)
    * В качестве ответа вам должен вернутсья массив слов 0-й страницы из 0-й группы:  
    ![response](screens/swagger-response.png)
