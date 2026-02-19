### Лабораторная работа №4. Облачное хранилище данных. Amazon S3
## Шаг 1. Подготовка
Указываем следующие данные:
1. Регион: eu-central-1 (Frankfurt).
2. Формат имён бакетов:
2.1. Публичный: cc-lab4-pub-kXX
2.2 Приватный: cc-lab4-priv-kXX
2.4 Локально создаю структуру каталогов и файлов, как показано ниже:
```
s3-lab/
├── public/
│   ├── avatars/
│   │   ├── user1.jpg
│   │   └── user2.jpg
│   └── content/logo.png
├── private/
│   └── logs/
│       └── activity.csv
└── README.md
```
## Шаг 2. Создание бакетов
В данной работе будет применено ACL 
1. Создание публичного бакета
```
Имя: cc-lab4-pub-kXX
Region: eu-central-1
Object Ownership: ACLs enabled (Can be configured using ACLs)
Block all public access: снять галочку (разрешить публичность)
```
![pub_buc](https://i.imgur.com/PgbzaHW.png)
2. Создание приватного бакета
![priv](https://i.imgur.com/Pjqmk8G.png)
Созданные 2 бакета
![cb](https://i.imgur.com/Oi8PLMv.png)
## Шаг 3. Загрузка объектов через AWS Management Console
1. Захожу в бакет cc-lab4-pub-kXX.
2. Перехожу в директорию avatars/ и нажмите Upload.
3. Загружаю файл user1.jpg из локальной папки s3-lab/public/avatars/.
![load](https://i.imgur.com/DnvYDA0.png)
4. После загрузки в пункте Permissions выдаю права Grant public-read access.
![prem](https://i.imgur.com/3G0EZ74.png)
## Шаг 4. Загрузка объектов через AWS CLI
1. Загрузка через CLI
команда:
```
aws s3 cp s3-lab/public/avatars/user2.jpg s3://cc-lab4-pub-kXX/avatars/user2.jpg --acl public-read
```
![user2](https://i.imgur.com/vuWBsLc.png)
2. Загрузка logo
![logo](https://i.imgur.com/JuvfZ22.png)
3. Загрузка логов (Загрузка такая же, только без разрешений)
## Шаг 5. Проверка доступа к объектам
Перейдя по ссылке можно увидить фотограйфию
```
https://cc-lab4-pub-k20.s3.eu-central-1.amazonaws.com/avatars/user1.png
```
![test](https://i.imgur.com/3SeChOG.png)

## Шаг 6. Версионирование объектов

Перехожу к logo затем выюиваю enable versioning
![ver](https://i.imgur.com/c61oxu9.png)
при загрузке заного версия изменилась
![111](https://i.imgur.com/0uPArOa.png)

## Шаг 7. Создание Lifecycle-правил для приватного бакета

В приватном бакете захожу в Management → Lifecycle rules → Create rule.
Имя: logs-archive
Префикс: logs/
![name](https://i.imgur.com/Y7hwsxm.png)
Actions:
Transition → Standard-IA через 30 дней
Transition → Glacier Deep Archive через 365 дней
Expiration → удалить через 1825 дней (5 лет)
Сохраняю правило: Create rule.
![rule](https://i.imgur.com/G5crOIA.png)

## Шаг 8. Создание статического веб-сайта на базе S3

![site](https://i.imgur.com/YaGLBmM.png)
![site2](https://i.imgur.com/DHPGhAF.png)

После когда заходим по ссылке будет виден сайт

![site3](https://i.imgur.com/5PHjVNO.png)

## Контрольные вопросы

Чем отличаются два способа управления доступом к бакетам в S3?

Object Ownership Enforced: современный и рекомендуемый режим — отключает и игнорирует ACL, делает владелецом объектов аккаунт владельца бакета, управление доступом через IAM и bucket policies. Упрощает безопасность и предотвращает случайную публикацию.
ACL (Access Control List): устаревший, даёт гранулярные права на уровне объектов/аккаунтов (grantee/permission). Полезен для некоторых сценариев совместного доступа между аккаунтами, но сложнее и легче приводит к ошибкам; не рекомендуется для новых решений.
Что означает опция “Block all public access” и зачем нужна данная настройка?

Опция блокирует любые публичные настройки доступа на уровне аккаунта или бакета: предотвращает создание публичных ACL, публичных bucket policy и доступ по публичным ссылкам. Нужна для предотвращения случайной или нежелательной публичной публикации данных и для соблюдения принципа минимальных прав.
Чем отличается ключ (object key) от имени файла?

Ключ (object key) — это уникальный идентификатор объекта внутри бакета (может содержать «/» и выглядеть как путь). «Имя файла» — просто часть ключа (обычно последний сегмент). В S3 нет реальной иерархии файловой системы: «папки» — это префиксы в ключах.
Что такое Storage Class в Amazon S3 и зачем они нужны?

Storage Class — класс хранения, определяющий стоимость, доступность, время отклика и опции восстановления данных (например Standard, Intelligent‑Tiering, Standard‑IA, One Zone‑IA, Glacier варианты). Используются для оптимизации затрат и производительности: часто меняют класс по жизненному циклу объектов в зависимости от частоты доступа и требований к восстановлению.
