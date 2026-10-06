# 📦 zeroskim Packages

> **Status: development stopped (October 6, 2026).** Both packages are frozen at v2.0.0, the final release. No new features are planned. zeroskim now lives on as the two standalone scripts (`zeroskim.py`, `zeroskim_gate.py`) used for hard gating and validation; see the [README](./README.md).

zeroskim is available as both a **Python (pip)** and **Node.js (npm)** package.

## Python (pip)

```bash
pip install zeroskim
```

### Usage as a library

```python
from zeroskim import zeroskim, require_zeroskim

# Read a skill with anti-skimming cache
zs = zeroskim(workspace_dir="/path/to/workspace")
result = zs.read("my-skill", session_id="abc123")

if result["content"]:
    print(result["content"])  # Full SKILL.md content
else:
    print("Already cached, proceed!")  # Unchanged

# Hard gate enforcement in skill scripts
require_zeroskim("my-skill", workspace_dir="/path/to/workspace")  # Exits if not read recently
```

### CLI

```bash
zeroskim <skill_name> [--session <id>] [--force] [--list]
```

## Node.js (npm)

```bash
npm install zeroskim
```

### Usage as a library

```javascript
const { zeroskim, requirezeroskim } = require('zeroskim');

// Read a skill with anti-skimming cache
const zs = new zeroskim({ workspaceDir: '/path/to/workspace' });
const result = zs.read('my-skill', { sessionId: 'abc123' });

if (result.content) {
    console.log(result.content);  // Full SKILL.md content
} else {
    console.log('Already cached, proceed!');  // Unchanged
}

// Hard gate enforcement in skill scripts
requirezeroskim('my-skill', { workspaceDir: '/path/to/workspace' });  // Exits if not read recently
```

### CLI

```bash
npx zeroskim <skill_name> [--session <id>] [--force] [--list]
```
