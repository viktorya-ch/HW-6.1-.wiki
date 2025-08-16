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