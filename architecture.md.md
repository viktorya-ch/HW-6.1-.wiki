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







Скриншот:

https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&dark=auto#G1zPY6TG_C3tzEQHriUp8GqPswdEobUlGp




