**Архитектура**
Диаграмма компонентов 
```mermaid
componentDiagram
component "Telegram Bot" as bot
component "REST API" as api
component "Recommendation Service" as service
component "Rule Management Service" as rule_service
component "User Repository" as user_repo
component "Dynamic Rule Repository" as dyn_repo
component "H2 Database" as h2
component "PostgreSQL" as pg
component "Caching Layer" as cache

bot-->api:HTTP
api-->service
service-->user_repo
service-->dyn_repo
user_repo-->h2
dyn_repo-->pg
service-->cache
cache-->h2

