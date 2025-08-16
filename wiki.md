Welcome to the HW-6.1- wiki!

**Документация (вики)**:
**Главная страница**
-Название: Рекомендательная система банка "Стар"
-Стек: Java 17, Spring Boot, H2, PostgreSQL, Telegram Bots API, Caffeine, JPA, JDBC, Liquibase.
-Описание: Система предоставляет персонализированные рекомендации банковских продуктов клиентам на основе их операций. Поддерживает управление правилами рекомендаций и статистику.
-Ссылки
-[Требования](requirements.md)
-[Архитектура](architecture.md)
-[REST API](api.md)
-[Развертывание](deployment.md)

**Требования (User Stories + Нефункциональные требования к проекту)**:
| ID |Тип | Описание | Статус|
| US01 | User Story | Как менеджер, я хочу создавать динамические правила рекомендаций, чтобы предлагать новые продукты. | Done |
| US02 | User Story | Как менеджер, я хочу удалять правила, чтобы убрать устаревшие рекомендации. | Done |
| US03 | User Story | Как менеджер, я хочу видеть статистику срабатывания правил, чтобы оценивать их эффективность. | Done |
| US04 | User Story | Как менеджер, я хочу получать рекомендации через REST API, чтобы видеть подходящие продукты. | Done |
| US05 | User Story | Как клиент, я хочу получать рекомендации через Telegram-bot, чтобы удобно получать предложения. | Done |
| US06 | User Story | Как оператор, я хочу сбрасывать кеш, чтобы обновить данные без перезапуска. | Done |
| US07 | User Story | Как оператор, я хочу видеть информацию о версии сервиса, для управления инфраструктурой. | Done |
| UF01 | Нефункциональное | Производительность: время ответа API не более 500 мс. | Done |
| UF02 | Нефункциональное | Масштабируемость: поддержка 1000 RPS. | Done |
| UF03 | Нефункциональное | Кеширование: повторные запросы к данным пользователя должны быть быстрее. | Done |

**Таблица отслеживания требований**:
| ID | GitHub Issue | Ветка | Merge Request|
| #101 | [Link](#101) | feature/dinamic-rules | [PR#201](#201) | Done |
| #102 | [Link](#102) | feature/recommendation-api | [PR#202](#202) | Done |
| #103 | [Link](#103) | feature/telegram-bot | [PR#203](#203) | Done |
| #104 | [Link](#104) | feature/rule-status | [PR#204](#204) | Done |
| #105 | [Link](#105) | feature/clear-caches | [PR#205](#205) | Done |
| #106 | [Link](#106) | feature/service-info | [PR#206](#206) | Done |
| #107 | [Link](#107) | feature/performance | [PR#207](#207) | Done |
| #108 | [Link](#108) | feature/load-test | [PR#208](#208) | Done |
| #109 | [Link](#109) | feature/liquibase | [PR#209](#209) | Done |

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

**REST API**
Документация будет доступна по адресу: `/v3/api-docs` и `/swagger-ui.html`

**Развертывание**
-Сервисы: PostgreSQL, Telegram Bot
-Сборка: `mvnw clean package`
-Запуск: `java-jar recommendation-service.jar`
-Переменные среды:
-`SPRING_DATASOURCE_H2_URL`-URL H2(read-only)
-`SPRING_DATASOURCE_POSTGRES_URL` -URL PostgreSQL
-`SPRING_DATASOURCE_POSTGRES_USERNAME`
-`SPRING_DATASOURCE_POSTGRES_PASSWORD`
-`TELEGRAM_BOT_TOKEN`