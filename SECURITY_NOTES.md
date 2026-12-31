2026-12-28

Current security baseline for recipe-box-api (http://localhost:5001):

- Anonymous `GET /recipes` returns all recipes, including the one with `"is_public": false`.
- Anonymous `PATCH /recipes/3` changed the title to `"Leaked family hot sauce"` and the change persisted.
- Anonymous `DELETE /recipes/4` returned `204 No Content`, and a follow-up `GET /recipes/4` returned `404 Not Found`.

Summary: Right now, my API allows anyone to perform these actions without logging in, so it is correct but not secure.
