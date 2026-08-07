# 12. API Documentation

## Purpose

Document the main API routes used by the application.

## Endpoints

| Method | Route | Purpose |
| --- | --- | --- |
| POST | /api/generate | Generate website HTML from a prompt |
| POST | /api/search | Search for inspiration content |
| POST | /api/clone | Clone website structure |
| POST | /api/tweak | Refine generated output |

## Example Request

```json
{
  "description": "A modern startup landing page",
  "style": "3d",
  "sections": ["hero", "features", "footer"]
}
```

## Response Shape

```json
{
  "html": "<section>...</section>"
}
```

## Error Handling

- Missing description returns a 400 error.
- Missing Gemini credentials returns a 500 error.
