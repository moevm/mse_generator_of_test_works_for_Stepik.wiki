1. Перейти по ссылке https://stepik.org/login?next=/oauth2/applications/ и авторизоваться в системе Stepic
2. Нажать "Новое приложение", либо перейти по https://stepik.org/oauth2/applications/register/
  - *Name* - **Название приложения**
  - *Client type* - **confidential**
  - *Authorization grant type* - **authorization-code**
  - *Redirect Uris* - **http://localhost:5000/auth/code**
4. Сохранить  
5. Выбранные параметры записать в файл config.json 
  - client_id : *client id*
  - client_secret : *client secret*
  - redirect_uri : *redirect uri*

Также добавить поле secret_key : **случайный ключ** последовательность символов не менее 10

**Внимание** не сообщать 3 лицам *Client id* и *Client secret*