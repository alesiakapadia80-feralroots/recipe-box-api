# Security baseline

2026-12-22

- Anonymous PATCH `/recipes/1` with `{"title": "Totally hacked shakshuka"}` → 200 OK, recipe is permanently updated.

- Anonymous GET `/recipes` → 200 OK, returns all recipes including `is_public: false` items (e.g. "Secret family hot sauce").

- Anonymous DELETE `/recipes/2` → 204 No Content, follow-up GET `/recipes/2` → 404 Not Found (recipe permanently deleted).