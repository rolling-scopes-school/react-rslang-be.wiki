# Создание mongodb в Mongo Atlas

1. Создайте аккаунт в  [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)

2. Выберите пробный бесплатный план:  
![create free cluster](screens/mongo-plan.png)

3. Выберите поставщика услуг и регион:  
![create free cluster](screens/mongo-region.png)

4. Нажмите "Create cluster".

5. Дождитесь создания кластера. панель кластера должна выглядеть так:  
![create free cluster](screens/mongo-cluster.png)

6. Перейдите в раздел "Database Access" в меню слева.

7. Нажмите "Add New Database User".

8. Введите логин и пароль для нового юзера и нажмите "Add User":  
![create free cluster](screens/mongo-user.png)

9. Перейдите в раздел "Network Access" в меню слева.

10. Нажмите "Add IP Address".

11. В появившемся меню нажмите "ALLOW ACCESS FROM ANYWHERE" (обратите внимание, что данный вариант мы будем использовать только в учебных целях, так как он не безопасен!):  
![create free cluster](screens/mongo-ip.png)

12. Вернитесь в раздел Clusters.

13. Нажмите "Connect" в меню вашего кластера:  
![connect to cluster](screens/mongo-connect.png)

14. В появившемся меню выберите "Connect your application" и скопируйте вашу строку подключения:  
![create free cluster](screens/mongo-connection.png)

15. замените ```<password>``` на пароль созданного вами пользователя, а ```<dbname>``` на "learnwords" (или любое другое по вкусу).

16. Ваша строка должна выглядеть примерно вот так:
```mongodb+srv://rsexample:rsexample@cluster0.lnsnz.mongodb.net/learnwords?retryWrites=true&w=majority```