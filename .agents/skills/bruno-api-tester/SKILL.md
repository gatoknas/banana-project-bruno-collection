---
name: bruno-api-tester
description: Create, update, and verify Bruno API request files (*.bru) in sync with banana-project-go-api's OpenAPI spec without leaking credentials. Use when adding or modifying endpoints, environments, or contract sync checks in banana-project-bruno-collection.
---

# Bruno API Collection Standards (`banana-project-bruno-collection`)

## 1. Zero-Secret Rule

- Never commit real bearer tokens, API keys, or production passwords in `*.bru` or `environments/` files.
- Always use Bruno runtime variables (`{{base_url}}`, `{{token}}`) and placeholder values in shared environments (e.g., `http://localhost:8082`).

## 2. Repo `.bru` Conventions

Place root requests in `snake_case` (`create_product.bru`, `get_categories.bru`) using `{{base_url}}/api/v1/...`, `auth: inherit`, and `Authorization: Bearer {{token}}` for authenticated routes:

```bru
meta {
  name: Create Product
  type: http
  seq: 11
}

post {
  url: {{base_url}}/api/v1/products
  body: json
  auth: inherit
}

headers {
  Authorization: Bearer {{token}}
}

body:json {
  {
    "name": "Banano",
    "description": "Banano individual de mesa",
    "categoryId": 2,
    "unitOfMeasureId": 1,
    "sellPrice": 900.0,
    "averageCost": 0.0,
    "isForSale": true,
    "requiresRecipe": true
  }
}
```

## 3. Contract Sync & Secret Verification (Matches `.github/workflows/bruno-ci.yml`)

Run both checks before finishing any collection change:

```powershell
pwsh ./scripts/check-sync.ps1
python ./scripts/secret_scanner.py
```

- Resolve any `MISSING` operations reported against `../banana-project-go-api/docs/swagger.json` by adding matching `.bru` files.
- Resolve any `ORPHAN` requests by removing or renaming stale `.bru` files after verifying backend changes.
