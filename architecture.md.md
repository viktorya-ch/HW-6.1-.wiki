**Архитектура**

Диаграмма компонентов:

Клиент-->API Gateway

Telegram Bot-->API Gateway

Admin UI-->API Gateway

API Gateway-->Recommendation Service

Recommendation Service-->H2 Database

Recommendation Service-->PostgreSQL

Recommendation Service-->Caffeine Cache

Recommendation Service-->RuleEngine

RuleEngine-->Static Rules

RuleEngine-->Dynamic Rules


Скриншот: 

https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&highlight=0000ff&edit=https%3A%2F%2Fapp.diagrams.net%2F%23G1ETDz8LI_0UJ2J3VHnm3az07I4r2jqUIo%23%257B%2522pageId%2522%253A%2522PIcdryNWZcKc-I05kO_n%2522%257D&layers=1&nav=1&dark=auto#G1ETDz8LI_0UJ2J3VHnm3az07I4r2jqUIo


***
Диаграмма деятельности

Начало-->Получить ID пользователя
Получить ID пользователя-->Загрузить статические правила
Загрузить статические правила-->Применить статические правила
Получить ID пользователя-->Загрузить динамические правила
Загрузить динамические правила-->Для каждого динамического правила
Для каждого динамического правила-->Проверить условие
Проверить условие-->Условия выполнены?
Условия выполнены?-->|Да| Добавить продукт в рекомендации
Условия выполнены?-->|Нет| Для каждого динамического правила
Добавить продукт в рекомендации-->Для каждого динамического правила
Для каждого динамического правила-->Объединить результаты
Объединить результаты-->Вернуть рекомендации
Вернуть рекомендации-->Конец


Скриншот:

https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&dark=auto#G1zPY6TG_C3tzEQHriUp8GqPswdEobUlGp


***
Диаграмма вариантов использования

A[Менеджер]-->A1
B[Клиент]-->B1
C[Оператор]-->C1
D[Аналитик]-->D1

A1[Управление динамическими правилами]
B1[Получение рекомендаций]
C1[Администрирование системы]
D1[Анализ эффективности]

A1-->A2[Создание нового правила]
A1-->A3[Просмотр всех правил]
A1-->A4[Удаление правил]
B1-->B2[Через REST API]
B1-->B3[Через Teltgram Bot]
C1-->C2[Сброс кеша рекомендаций]
C1-->C3[Просмотр информации о сервисе]
D1-->D2[Просмотр статистики срабатываний]
D1-->D3[Анализ популярности продукта]



Скриншот:

https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&dark=auto#G1ztg3HYsPsc_6JXn1oHFQRIYNYDfw8ahi

***

