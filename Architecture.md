# Architecture

## Overview
Recommendation Service is a Spring Boot application that provides banking product recommendations through REST API and Telegram bot.

The application uses:
- **REST controllers** for external HTTP requests
- **services** for business logic
- **repositories** for access to H2 and PostgreSQL
- **rule classes** for static recommendation logic
- **dynamic rule evaluator** for runtime rule processing
- **Telegram bot listener** for chat-based recommendation requests

## Main components
- **RecommendationController** — handles recommendation requests by `user_id`
- **RuleController** — handles creation, listing, deletion, and statistics of dynamic rules
- **ManagementController** — handles cache clearing and service info endpoints
- **RecommendationService** — combines static and dynamic recommendation logic
- **DynamicRuleService** — manages dynamic rules and statistics
- **TelegramRecommendationService** — handles recommendation generation for Telegram bot
- **RecommendationBotUpdatesListener** — processes incoming Telegram bot messages
- **RecommendationsRepository** — works with H2 data source
- **DynamicRuleRepository / RuleStatsRepository** — work with PostgreSQL
- **UsersRepository** — finds users by username for Telegram bot

## External systems
- **Telegram Bot API** — receives incoming bot updates and sends response messages
- **H2 Database** — stores read-only users, products, and transactions
- **PostgreSQL** — stores dynamic rules and rule trigger statistics

## Component Diagram
The component diagram should show:
- incoming calls from:
  - User → REST API
  - User → Telegram bot
  - Manager → Rule API
  - External System → Management API
- internal components:
  - controllers
  - services
  - repositories
  - static rule classes
  - dynamic rule evaluator
- outgoing calls from application to:
  - Telegram Bot API
  - H2 Database
  - PostgreSQL

## Activity Diagram
The activity diagram for recommendation generation should show:
1. Receive recommendation request
2. Load static recommendation rules
3. Check static rules for the user
4. Load dynamic rules
5. Evaluate dynamic rules
6. If a dynamic rule matches:
   - add recommendation to result
   - increment rule trigger counter
7. Merge static and dynamic recommendations
8. Return formatted response

The diagram should include branches for:
- static rule matched / not matched
- dynamic rule matched / not matched
- Telegram bot request / REST API request
## Component Diagram
<img width="395" height="871" alt="image" src="https://github.com/user-attachments/assets/70b4accc-7ea6-48f1-9236-4620c3064709" />

## Activity Diagram
<img width="739" height="482" alt="image" src="https://github.com/user-attachments/assets/29a91d3b-7e66-4652-bb79-0e12b86def35" />

