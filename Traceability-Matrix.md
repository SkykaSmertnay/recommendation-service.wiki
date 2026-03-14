# Traceability Matrix

| Requirement ID | Requirement | Related Issue(s) | Branch / PR |
|---|---|---|---|
| FR-1 | Static recommendations | Issue for static recommendation logic | develop / PR for static rules |
| FR-2 | Dynamic recommendations | Issue for dynamic rule creation | develop2 / PR for dynamic rules |
| FR-3 | Get recommendations by user ID | Issue for recommendation endpoint | develop / PR for recommendation endpoint |
| FR-4 | Get recommendations by username in Telegram bot | Issue for Telegram bot command | develop2 / PR for Telegram bot |
| FR-5 | Delete dynamic rule | Issue for dynamic rule deletion | develop2 / PR for dynamic rules |
| FR-6 | View dynamic rule statistics | Issue for rule statistics | develop2 / PR for rule stats |
| FR-7 | Clear caches | Issue for cache management endpoint | develop2 / PR for management endpoints |
| FR-8 | Get service info | Issue for service info endpoint | develop2 / PR for management endpoints |
| NFR-1 | API response time / cache optimization | Issue for caching | develop2 / PR for caching |
| NFR-2 | Error visibility | Common development / logging support | main project history |
| NFR-3 | Maintainability | Issues for architecture split into controllers, services, repositories, rules | all implementation branches |

## Notes
Each requirement should be linked to one or more GitHub Issues from the project board.

If possible, each Issue should additionally contain:
- requirement ID in the title or description;
- branch name where implementation was done;
- link to the related Pull Request / Merge Request.