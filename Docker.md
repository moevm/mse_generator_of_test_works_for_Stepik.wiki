# Работа с Docker

***

## Сборка образа

1. Зайти в **корневую** директорию проекта

2. Команда

`docker build -t mse_generator .`

***

## Запуск

1.
`docker run -d -p <port>:5000 --rm mse_generator`

2. Приложение находится на **http://localhost:<port>**