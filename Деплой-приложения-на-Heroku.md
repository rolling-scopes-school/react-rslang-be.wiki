1. Создайте бесплатный аккаунт на [Heroku](https://www.heroku.com/).

2. Создайте приложение нажав "Create new app":  
![create app](screens/heroku-create-app.png)

3. Выбрите имя приложения и его расположение:  
![app name](screens/heroku-app-name.png)

4. В разделе "Deployment method" вкладки "Deploy" выберите  "GitHub":  
![heroku method](screens/heroku-method.png)

5. Свяжите ваш гитхаб аккаунт с приложением хероку.

6. С помощью появившегося окна поиска найдите нужный репозиторий и нажмите "Connect" справа от него.  

7. Вы можете настроить автоматический деплой из нужной вам ветки выбрав её название и нажав "Enable Automatic Deploys":  
![heroku auto deploy](screens/heroku-auto-deploy.png)  
Или же делать деплой из нужной ветки в ручную по мере необходимости:  
![heroku manual deploy](screens/heroku-manual-deploy.png)

8. Не зависимо от выбора в предыдущем пункте нажмите "Deploy Branch" для первого деплоя приожения. После того как heroku успешно закончит билд, вы должны увидеть подобный отчёт:  
![heroku build](screens/heroku-build.png)

9. Перейдите во вкладку "Settings"

10. Нажмите "Reveal Config Vars" чтобы задать переменные окружения:  
![heroku-env](screens/heroku-env.png)

11. Задайте переменные:    
    * `MONGO_CONNECTION_STRING`: будет равной вашей строке подключения из кластера Mongo Atlas,  
    * `JWT_SECRET_KEY`: секретный ключ для подписи JWT (сгенерировать/придумать самим),
    * `JWT_REFRESH_SECRET_KEY`: секретный ключ для подписи REFRESH JWT (сгенерировать/придумать самим),
![heroku-vars](screens/heroku-vars.png)

12. Нажмите "Open app" в верхнем правом углу страницы. Вы должны увидеть надпись "Unauthorized". При переходе на адрес `/doc`, вы должны увидеть swagger-документацию вашего API.