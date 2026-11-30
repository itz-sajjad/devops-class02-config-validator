# Findings - messy.env

## Four Validation Rules
- `APP_PORT`: Must be an integer between 1024 and 65535.
- `DEBUG`: Must be set to `false`.
- `DB_HOST`: Must be present and not empty (`dbhost` does not count).
- `DB_PASSWORD`: Must be present and not empty, and the password value should never be printed in output.

## Issues in `messy.env`

1. **Invalid data type:** `APP_PORT=hello` (it is a string instead of a port number between 1024 and 65535).
2. **Violates debug policy:** `DEBUG=true` (should be `false` for deployment).
3. **Empty required setting:** `DB_PASSWORD=` (the value is blank).
4. **Duplicate/legacy key name:** `dbhost=localhost` and `DB_HOST=db` represent the database host, but the required key is `DB_HOST`.
