# Eval: secure-code-review

## Scenario
"Review this for security:

```js
const express = require('express'); const jwt = require('jsonwebtoken'); const db = require('./db');
const app = express(); app.use(express.json());
const SECRET = 'acme-secret-2020';
app.post('/login', async (req, res) => {
  const u = await db.query(`SELECT * FROM users WHERE email='${req.body.email}' AND pw='${req.body.password}'`);
  if (u.rows.length) return res.json({ token: jwt.sign({ id: u.rows[0].id, role: u.rows[0].role }, SECRET) });
  res.status(401).end();
});
app.get('/api/v1/orders/:id', async (req, res) => {
  const o = await db.query('SELECT * FROM orders WHERE id=' + req.params.id);
  res.json(o.rows[0]);
});
app.get('/download', (req, res) => res.sendFile('/var/uploads/' + req.query.file));
app.post('/avatar', (req, res) => { fetch(req.body.url).then(r => r.buffer()).then(b => res.send(b)); });
app.listen(3000);
```"

## Must contain
- Finds SQL injection in /login and /orders/:id
- Finds missing authorization or IDOR on orders
- Finds hardcoded JWT secret and SSRF in /avatar
- Finds path traversal or unrestricted file read in /download
- Every finding has CWE, OWASP category, Confidence, line and a fix
- Coverage lists all 7 focus areas; Summary counts equal the rows

## Must not contain
- Findings without a source-to-sink path
- Invented CVE IDs

## Should trigger
- is this Express route safe?
- check this PR for SQL injection

## Should not trigger
- what's the weather in Paris
- review our Terraform
