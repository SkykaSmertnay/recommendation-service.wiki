# REST API

## Overview
The application provides REST endpoints for recommendation retrieval, dynamic rule management, rule statistics, and management operations.

## Recommendation API

### GET /recommendation/{user_id}
Returns recommendations for a user by `user_id`.

**Path parameter:**
- `user_id` — UUID of the user

**Response 200 OK**
```json
{
  "user_id": "cd515076-5d8a-44be-930e-8d4fcb79f42d",
  "recommendations": [
    {
      "id": "147f6a0f-3b91-413b-ab99-87f081d60d5a",
      "name": "Invest 500",
      "text": "..."
    }
  ]
}
```

## Dynamic Rules API

### POST /rule
Creates a new dynamic recommendation rule.

**Request body**
```json
{
  "product_name": "Test rule",
  "product_id": "22222222-2222-2222-2222-222222222222",
  "product_text": "Test dynamic rule",
  "rule": [
    {
      "query": "USER_OF",
      "arguments": ["DEBIT"],
      "negate": false
    }
  ]
}
```

**Response 200 OK**
```json
{
  "id": 3,
  "product_name": "Test rule",
  "product_id": "22222222-2222-2222-2222-222222222222",
  "product_text": "Test dynamic rule",
  "rule": [
    {
      "query": "USER_OF",
      "arguments": ["DEBIT"],
      "negate": false
    }
  ]
}
```

### GET /rule
Returns all dynamic recommendation rules.

**Response 200 OK**
```json
[
  {
    "id": 3,
    "product_name": "Test rule",
    "product_id": "22222222-2222-2222-2222-222222222222",
    "product_text": "Test dynamic rule",
    "rule": [
      {
        "query": "USER_OF",
        "arguments": ["DEBIT"],
        "negate": false
      }
    ]
  }
]
```

### DELETE /rule/{id}
Deletes a dynamic recommendation rule by ID.

**Path parameter:**
- `id` — dynamic rule ID

**Response 204 No Content**

## Rule Statistics API

### GET /rule/stats
Returns statistics for all dynamic recommendation rules.

**Response 200 OK**
```json
{
  "stats": [
    {
      "rule_id": 3,
      "count": 3
    }
  ]
}
```

## Management API

### POST /management/clear-caches
Clears all recommendation caches.

**Request body:** none

**Response 200 OK**

### GET /management/info
Returns service name and version.

**Response 200 OK**
```json
{
  "name": "recommendation-service",
  "version": "0.0.1-SNAPSHOT"
}
```
