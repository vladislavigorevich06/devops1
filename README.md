

# -LO02_-_Linux

**Цель работы**
Написать bash-скрипт, добавляющий город, выводящий температуру и влажность; настроить nginx; запускать скрипт по cron раз в минуту с записью результата в index.html.

### 1. Открытое ПО
Установка необходимых пакетов (веб-сервер Nginx, утилиты `jq` для работы с JSON и `curl` для запросов):
```bash
sudo apt update
sudo apt install nginx jq curl -y
```

### 2. Создание index.html
Создание файла в директории веб-сервера и выдача прав на запись:
```bash
sudo touch /var/www/html/index.html
sudo chmod a+w /var/www/html/index.html
ls -l /var/www/html/
```
<img width="704" height="115" alt="image" src="https://github.com/user-attachments/assets/434cde9e-5550-4603-a262-0c8983a10c80" />



### 3. Проверка API погоды
Сохранение данных о погоде в формате JSON во временный файл и извлечение нужных параметров (температура и влажность) с помощью `jq`:
```bash
curl -s --max-time 60 "wttr.in/Perm?format=j1" -o /tmp/weather.json
jq -r '.["current_condition"][0] | .temp_C, .humidity' /tmp/weather.json
```
<img width="925" height="65" alt="image" src="https://github.com/user-attachments/assets/af79eefe-99f8-461f-a74e-fc4fd02f1e22" />


### 4. Скрипт ~/weather.sh
Создание bash-скрипта, который принимает название города, получает данные и генерирует HTML-файл:
```bash
nano ~/weather.sh
chmod +x ~/weather.sh
sudo ~/weather.sh Perm
```
<img width="515" height="202" alt="image" src="https://github.com/user-attachments/assets/91728c80-2d8e-48f6-851f-22b732249ab9" />



### 5. Настройка и проверка cron
Добавление задачи в планировщик `cron` для запуска скрипта каждую минуту от имени `root` (чтобы избежать ошибок доступа `Permission denied` при записи в директорию Nginx). В качестве пути указан `/home/admin1/weather.sh`.

```bash
sudo crontab -e
```
Добавлено:
```text
* * * * * /home/admin1/weather.sh Perm >> /tmp/weather_cron.log 2>&1
```

Проверка статуса службы cron:
```bash
service cron status
```
<img width="974" height="484" alt="image" src="https://github.com/user-attachments/assets/553f1590-75e6-46dc-99d7-518a75b84bed" />


### 6. Доказательство работы cron
Через 1–2 минуты после настройки cron проверяем обновление файла через веб-сервер:
```bash
curl 127.0.0.1/weather.html
```
<img width="613" height="194" alt="image" src="https://github.com/user-attachments/assets/afa69177-a0ac-4f91-93aa-530cd1ebbe7c" />


**Вывод**
Освоены: написание bash-скриптов (аргументы, here-doc), парсинг JSON через `jq`, настройка веб-сервера Nginx и прав доступа к файлам, а также настройка планировщика задач `cron`. Все требования задания выполнены.

***
