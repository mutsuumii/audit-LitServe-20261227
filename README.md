# Security audit: Lightning-AI/LitServe

Date: 2026-12-27 | Auditor: [mutsuumii](https://github.com/mutsuumii)

## Summary

Found 10 issue(s): 10 critical.

## Findings

### 1. [CRITICAL] Insecure deserialization

**CWE-502** | `tests/unit/test_utils.py` line 32

Deserializing untrusted data with pickle or yaml.load. Attacker executes arbitrary code.

```
isinstance(pickle.loads(dump_exception(exc)), HTTPException)
```

**Fix:** Use json for data, yaml.safe_load() for YAML. Never unpickle untrusted input.
---

### 2. [CRITICAL] Insecure deserialization

**CWE-502** | `tests/unit/test_utils.py` line 33

Deserializing untrusted data with pickle or yaml.load. Attacker executes arbitrary code.

```
assert pickle.loads(dump_exception(exc)).detail == "Custom Lit error"
```

**Fix:** Use json for data, yaml.safe_load() for YAML. Never unpickle untrusted input.
---

### 3. [CRITICAL] Insecure deserialization

**CWE-502** | `tests/unit/test_utils.py` line 34

Deserializing untrusted data with pickle or yaml.load. Attacker executes arbitrary code.

```
assert pickle.loads(dump_exception(exc)).status_code == 400
```

**Fix:** Use json for data, yaml.safe_load() for YAML. Never unpickle untrusted input.
---

### 4. [CRITICAL] Insecure deserialization

**CWE-502** | `tests/unit/test_utils.py` line 62

Deserializing untrusted data with pickle or yaml.load. Attacker executes arbitrary code.

```
loaded = pickle.loads(dump_exception(exc))
```

**Fix:** Use json for data, yaml.safe_load() for YAML. Never unpickle untrusted input.
---

### 5. [CRITICAL] Insecure deserialization

**CWE-502** | `src/litserve/server.py` line 352

Deserializing untrusted data with pickle or yaml.load. Attacker executes arbitrary code.

```
response = pickle.loads(response)
```

**Fix:** Use json for data, yaml.safe_load() for YAML. Never unpickle untrusted input.
---

### 6. [CRITICAL] Insecure deserialization

**CWE-502** | `tests/unit/test_zmq_queue.py` line 62

Deserializing untrusted data with pickle or yaml.load. Attacker executes arbitrary code.

```
assert pickle.loads(data) == "test_data"
```

**Fix:** Use json for data, yaml.safe_load() for YAML. Never unpickle untrusted input.
---

### 7. [CRITICAL] Insecure deserialization

**CWE-502** | `tests/unit/test_zmq_queue.py` line 70

Deserializing untrusted data with pickle or yaml.load. Attacker executes arbitrary code.

```
assert pickle.loads(data) == complex_data
```

**Fix:** Use json for data, yaml.safe_load() for YAML. Never unpickle untrusted input.
---

### 8. [CRITICAL] Command injection via shell=True

**CWE-78** | `tests/e2e/test_e2e.py` line 68

User input passed to a shell command. Attacker can execute arbitrary OS commands.

```
output = subprocess.run("python client.py", shell=True, capture_output=True, text=True).stdout
```

**Fix:** Use subprocess.run(['cmd', arg], shell=False). Never build shell strings from input.
---

### 9. [CRITICAL] Command injection via shell=True

**CWE-78** | `tests/e2e/test_e2e.py` line 79

User input passed to a shell command. Attacker can execute arbitrary OS commands.

```
output = subprocess.run("python client.py", shell=True, capture_output=True, text=True).stdout
```

**Fix:** Use subprocess.run(['cmd', arg], shell=False). Never build shell strings from input.
---

### 10. [CRITICAL] Insecure deserialization

**CWE-502** | `src/litserve/utils.py` line 82

Deserializing untrusted data with pickle or yaml.load. Attacker executes arbitrary code.

```
pickle.loads(data)  # the response consumer must be able to load it too
```

**Fix:** Use json for data, yaml.safe_load() for YAML. Never unpickle untrusted input.
---
