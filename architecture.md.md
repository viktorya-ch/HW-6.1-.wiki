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
 

![screenshot](https://github.com/viktorya-ch/HW-6.1-/blob/master/%D0%A1%D0%BD%D0%B8%D0%BC%D0%BE%D0%BA%20%D1%8D%D0%BA%D1%80%D0%B0%D0%BD%D0%B0_23-8-2025_173933_viewer.diagrams.net.jpeg)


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

