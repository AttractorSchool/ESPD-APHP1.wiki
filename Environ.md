## Добавления .env файла
- В корне проекта копируем файл .env.example командой (Ctrl + C) и вставляем (Ctrl + V) 
- Называем файл .env
- Файл .env необходим для конфигурации подключения к сервисам.
- В файле редактируете поля которые в скобках
```
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=laravel 
DB_USERNAME=(имя пользователя)
DB_PASSWORD=(пароль)
```
Затем приминяем миграции командой:
```
php artisan migrate --seed
```