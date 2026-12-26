# OWASP Top 10:2025 to CWE lookup

Sources: top10.owasp.org/2025 category pages (CWE lists read directly) and cwe.mitre.org Top 25 (2026 list).
Each row shows common CWEs from the OWASP mapping. Rows A03 and A06 were not read: unverified.

| OWASP 2025 | Common CWEs (verified in OWASP mapping) |
|---|---|
| A01 Broken Access Control | 22, 200, 284, 352, 601, 639, 862, 863, 918 |
| A02 Security Misconfiguration | 16, 489, 611, 614, 1004, 942 |
| A03 Software Supply Chain Failures | unverified |
| A04 Cryptographic Failures | 319, 327, 328, 330, 338, 916, 347 |
| A05 Injection | 20, 77, 78, 79, 89, 94, 98, 643, 917 |
| A06 Insecure Design | unverified |
| A07 Authentication Failures | 287, 288, 306, 307, 384, 613, 798 |
| A08 Software or Data Integrity Failures | 345, 494, 502, 829, 915 |
| A09 Logging and Alerting Failures | 117, 223, 532, 778 |
| A10 Mishandling of Exceptional Conditions | 209, 248, 252, 476, 703, 754, 755 |

Not mapped to a 2025 category (use OWASP "n/a"): memory safety CWE-787, 125, 416, 120, 121, 122. CWE-770 and CWE-269 not seen in the mapped lists read: mark unverified.

CWE Top 25 (2026) in rank order: 79, 78, 89, 306, 284, 94, 22, 502, 416, 862, 20, 787, 918, 287, 434, 122, 288, 269, 121, 125, 200, 863, 693, 77, 98.

## Sinks by language (examples, not exhaustive)

| Language | SQL / command / code | Deserialization | File / network |
|---|---|---|---|
| Python | cursor.execute with f-string, os.system, subprocess shell=True, eval, exec | pickle.loads, yaml.load | open, send_file, requests.get(user URL) |
| JavaScript/Node | query with template string, child_process.exec, eval, Function | node-serialize, unsafe JSON revive | fs paths, res.sendFile, fetch(user URL), innerHTML |
| Java | Statement.executeQuery with concat, Runtime.exec, SpEL, ScriptEngine | ObjectInputStream.readObject | new File(user path), URL.openConnection |
| C# | SqlCommand with concat, Process.Start, Razor Html.Raw | BinaryFormatter, TypeNameHandling.All | Path.Combine, HttpClient(user URL) |
| Go | db.Query with Sprintf, exec.Command("sh","-c"), text/template | gob, yaml.Unmarshal into interface | filepath.Join, http.Get(user URL) |
| PHP | mysqli_query with concat, system, eval, include | unserialize | include, move_uploaded_file, file_get_contents(URL) |
| C/C++ | system, popen, sprintf | custom parsers | strcpy, memcpy, gets, unchecked length |
