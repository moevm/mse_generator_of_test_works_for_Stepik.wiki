## Подготовка файла конфигурации:  
Поместить в **корневую** директорию проекта файл config.json со следующим содержимым:
```
{
    "secret_key": "...",
    "client_id": "...",
    "client_secret": "...",
    "domen" : "http://localhost:5000",
    "auth_path": "/auth/code",
    "debug": true
}
```
где secret_key - случайный набор символов длиной > 10, client_id и client_secret - параметры приложения [Stepic API](https://stepik.org/login?next=/oauth2/applications/)
## Сборка образа

1. Зайти в **корневую** директорию проекта

2. Команда

`docker build -t mse_generator .`

***

## Запуск

1. Команда
`docker run -d -p 5000:5000 --rm mse_generator`

2. Приложение находится на **http://localhost:5000**