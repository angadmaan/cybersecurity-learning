# Day 19 - SQL Injection Concepts (Oct 31)

Focused on SQL injection (SQLi) today. I already know basic SQL queries from coursework, so seeing how string concatenation breaks them was pretty straightforward.

The root cause is always the same: taking user input and gluing it directly into a SQL query string instead of treating it as data. For example:
```sql
SELECT * FROM users WHERE username = '$user' AND password = '$pass';
```
If someone types `' OR 1=1 --` into the username field, the query logic changes, the `WHERE` clause evaluates to true, and `--` comments out the rest of the statement.

Reviewed the three main types of SQLi:
- **In-band (Classic)**: Error-based (database errors leak table or column names) and UNION-based (using `UNION SELECT` to pull data from other tables directly into the page output).
- **Inferential (Blind)**: The app doesn't print database results or errors, so you infer data one bit at a time using boolean conditions (`AND 1=1` vs `AND 1=2`) or time delays (`SLEEP(5)`).
- **Out-of-band**: Rare, triggers DNS or HTTP requests from the database server to an attacker-controlled server.

For defense, parameterized queries (prepared statements) are the real fix because the database compiles the query structure separately from the user-supplied parameters. Input validation and least-privilege database accounts help reduce impact, though they don't replace prepared statements.
