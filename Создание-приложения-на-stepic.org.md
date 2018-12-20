1. Перейти по ссылке https://stepik.org/login?next=/oauth2/applications/ и авторизоваться в системе Stepic
2. Нажать "Новое приложение", либо перейти по https://stepik.org/oauth2/applications/register/
  - *Name* - **Название приложения**
  - *Client type* - **confidential**
  - *Authorization grant type* - **authorization-code**
  - *Redirect Uris* - **URL**, на который stepic.org перенаправит пользователя после авторизации. Это необходимо для получения *token* доступа на сервере с помощью параметров, переданных в данном *url*. **URL** состоит из двух частей: *<domen>*/*<auth_path>*. *domen* - домен, на котором работает приложение (в случае локального запуска следует указать http://localhost:5000). *auth_path* - маршрут, по которому будет перенаправлен пользователь и по которому сервер будет ожидать GET запрос. Пример полного **URL**: *http://localhost:5000/auth/code*
4. Сохранить  
5. Выбранные параметры записать в файл config.json 
  - client_id : *client id*
  - client_secret : *client secret*
  - redirect_uri : *redirect uri*
  - domen: *domen* (например http://localhost:5000)
  - auth_path: *auth_path* (например /auth/code)

Также добавить поле secret_key : **случайный ключ** последовательность символов не менее 20 символов, сгенерировать ключ можно следующим образом
```
import os
os.urandom(24)
```
Последнее поле в конфигурационном файле **debug**: *true*/*false* - работает приложение в режиме отладки или нет

**Внимание** не сообщать 3 лицам *Client id* и *Client secret*