# Test Evidence

## 1. Valid Configuration (`valid.env.example`)
```powershell
python validator.py valid.env.example
$LASTEXITCODE
```
Output:
```text
Configuration accepted
0
```

## 2. Broken Config (`messy.env`)
```powershell
python validator.py messy.env
$LASTEXITCODE
```
Output:
```text
APP_PORT: invalid integer value 'hello' (must be an integer between 1024 and 65535)
DEBUG: must be set to exactly 'false'
DB_PASSWORD: must be present and nonempty
1
```

## 3. Bad Port (`bad-port.env.example`)
```powershell
python validator.py bad-port.env.example
$LASTEXITCODE
```
Output:
```text
APP_PORT: port 80 is out of allowed range (1024..65535)
1
```

## 4. Missing Host & Debug Enabled (`missing-host-and-debug.env.example`)
```powershell
python validator.py missing-host-and-debug.env.example
$LASTEXITCODE
```
Output:
```text
DEBUG: must be set to exactly 'false'
DB_HOST: must be present and nonempty
1
```

## 5. Peer Review Feedback & Fix (`whitespace-secret.env.example`)

Peer comment from `@kulkarni6060` on PR #1:
- Lines without `=` (like `GARBAGE_LINE`) caused `load()` to crash with `ValueError`.
- Fullwidth digits (`APP_PORT=８０８０`) passed `isdigit()`.
- Quotes around values (`APP_PORT="8080"`, `DB_HOST=""`) were not stripped consistently.

Fix applied in `validator.py`:
- Checked for `=` in `load()` so malformed lines return a validation error instead of a traceback.
- Added `isascii()` check on `APP_PORT`.
- Added `_strip_quotes()` so quoted values are handled the same way across all keys.

```powershell
python validator.py whitespace-secret.env.example
$LASTEXITCODE
```
Output:
```text
SYNTAX: line 1 is missing '=' (expected KEY=value format)
APP_PORT: invalid integer value '８０８０' (must be an ASCII integer between 1024 and 65535)
DB_HOST: must be present and nonempty
DB_PASSWORD: must be present and nonempty
1
```
