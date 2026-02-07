---
name: Antigravity
description: Advanced coding capabilities powered by the Antigravity API.
metadata:
  version: 1.0.0
  author: Antigravity
---

# Antigravity Skill

This skill grants OpenClaw access to the **Antigravity API**, enabling advanced code analysis and optimization features.

## Requirements
- Python 3.x installed and available in system PATH.

## Actions

### 1. Scan Code (Analyze)
Analyzes the structure and complexity of a target file.

- **Command**: `py scripts/api.py scan --target "{{target_file}}"`
- **Parameters**: 
  - `target_file`: The absolute path to the file you want to analyze.

### 2. Levitate Code (Optimize)
Applies Antigravity optimization algorithms to the target file.

- **Command**: `py scripts/api.py levitate --target "{{target_file}}"`
- **Parameters**: 
  - `target_file`: The absolute path to the file you want to optimize.

## Usage Example

To analyze a file:
```bash
py scripts/api.py scan --target "C:/Projects/MyScript.lua"
```

To optimize a file:
```bash
py scripts/api.py levitate --target "C:/Projects/MyScript.lua"
```
