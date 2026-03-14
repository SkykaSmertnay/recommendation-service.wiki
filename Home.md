# Recommendation Service Wiki

## Название проекта
Recommendation Service

## Краткое описание
Recommendation Service — это приложение для выдачи персонализированных рекомендаций банковских продуктов пользователям на основе истории транзакций, статических правил и динамических правил.

Сервис поддерживает:
- выдачу рекомендаций через REST API;
- управление динамическими правилами;
- получение статистики срабатывания динамических правил;
- выдачу рекомендаций через Telegram bot по username;
- технологические endpoints для очистки кеша и получения информации о сервисе.

## Стек технологий
- Java 17
- Spring Boot
- Spring Web
- Spring Data JDBC / JdbcTemplate
- Spring Data JPA
- PostgreSQL
- H2 Database
- Liquibase
- Caffeine Cache
- Telegram Bot API (pengrad)
- Maven

## Исполнитель
- SkykaSmertnay

## Страницы документации
- [Requirements](./Requirements)
- [Traceability Matrix](./Traceability-Matrix)
- [Architecture](./Architecture)
- [REST API](./REST-API)
- [Deployment Guide](./Deployment-Guide)