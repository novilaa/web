Лабораторная работа №1: Nginx + Docker
👩‍💻 Автор
ФИО: Новиков Илья Владимирович
Группа: 3МО-РИСКУ

📌 Описание задания
Создать веб-сервер в Docker с использованием Nginx и подключить HTML-страницу.
Результат доступен по адресу http://localhost:8080.

⚙️ Как запустить проект
Клонировать репозиторий:
git clone <[ссылка на репозиторий](https://github.com/novilaa/web.git)>
cd nginx-lab
Запустить контейнеры:

docker-compose up -d --build
Открыть в браузере: http://localhost:8080 📂 Содержимое проекта

docker-compose.yml — описание сервиса Nginx

code/index.html — главная HTML-страница

screenshots/ — все скриншоты

📸 Скриншоты работы

<img width="973" height="501" alt="image" src="https://github.com/user-attachments/assets/b6003404-34b5-442e-b0a7-2a58f8e184cc" />
<img width="1286" height="374" alt="image" src="https://github.com/user-attachments/assets/abe6220e-cd7b-4118-88c7-43c91cad8936" />
<img width="955" height="251" alt="image" src="https://github.com/user-attachments/assets/67909409-b710-4a80-a04d-0755283f3418" />
<img width="989" height="314" alt="image" src="https://github.com/user-attachments/assets/ac96b4ca-d530-484a-8b94-41c0bbddbd01" />
<img width="1036" height="332" alt="image" src="https://github.com/user-attachments/assets/b9cd29ee-0782-4ec8-9593-f0f40214cccf" />
<img width="636" height="259" alt="image" src="https://github.com/user-attachments/assets/80cb4a28-8f33-4451-8b7a-73147f5b41d0" />







✅ Результат Сервер в Docker успешно запущен, Nginx отдаёт мою HTML-страницу.
