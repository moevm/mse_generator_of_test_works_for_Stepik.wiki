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
где secret_key - случайный набор символов длиной > 10, client_id и client_secret - параметры приложения [Stepic API](https://stepik.org/login?next=/oauth2/applications/). **Подробнее** о создании приложения и конфигурационном файле можно прочитать в разделе [Wiki](https://github.com/moevm/mse_generator_of_test_works_for_Stepik/wiki/%D0%A1%D0%BE%D0%B7%D0%B4%D0%B0%D0%BD%D0%B8%D0%B5-%D0%BF%D1%80%D0%B8%D0%BB%D0%BE%D0%B6%D0%B5%D0%BD%D0%B8%D1%8F-%D0%BD%D0%B0-stepic.org)
## Сборка образа

1. Зайти в **корневую** директорию проекта

2. Команда

`docker build -t mse_generator .`

***

## Запуск

1. Команда
`docker run -p 5000:5000 mse_generator:latest`  
Либо, без блокировки терминала:  
`docker run -d -p 5000:5000 mse_generator:latest`  

2. Приложение находится на **http://localhost:5000**