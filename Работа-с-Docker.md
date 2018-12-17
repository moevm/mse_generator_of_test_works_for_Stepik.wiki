## Сборка образа

1. Зайти в **корневую** директорию проекта

2. Команда

`docker build -t mse_generator .`

***

## Запуск

1. Команда
`docker run -d -p 5000:5000 --rm mse_generator`

2. Приложение находится на **http://localhost:5000**