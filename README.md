# Сборка образа

docker build -t landing-page .

# Запуск контейнера

docker run -p 3000:80 landing-page

# Или с помощью docker-compose

docker-compose up -d
