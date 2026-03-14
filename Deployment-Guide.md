# Deployment Guide

## Required services
To run the application in a working environment, the following services are required:
- Java 17
- PostgreSQL
- H2 database file with recommendation data
- Telegram bot token (for Telegram bot functionality)

## Build
Build the application JAR archive with:
```bash
.\mvnw.cmd package
```

## Run
Run the application with:
```bash
java -jar target/recommendation-service-0.0.1-SNAPSHOT.jar
```

## Required configuration
The application requires Spring Boot configuration values / environment variables for database access and Telegram bot integration.

### Environment variables
- `TELEGRAM_BOT_TOKEN`
- `SPRING_DATASOURCE_URL`
- `SPRING_DATASOURCE_USERNAME`
- `SPRING_DATASOURCE_PASSWORD`
- `APPLICATION_RECOMMENDATIONS_DB_URL`

## Notes
- `SPRING_DATASOURCE_*` variables are used for PostgreSQL connection
- `APPLICATION_RECOMMENDATIONS_DB_URL` is used for H2 recommendation database access
- if Telegram bot functionality is required, `TELEGRAM_BOT_TOKEN` must be set