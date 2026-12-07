# ljson — Ultra-fast JSON parser/validator in LisaacΩ

**ljson** is a zero-dependency, high-speed JSON parser and validator written in **LisaacΩ**, compiled to native C + machine code.

---

## Benchmark Results

Measured on Windows (PowerShell `Measure-Command`) parsing a **20 MB JSON file** (200,000 objects, 600,000+ strings, 400,000+ numbers):

| Tool | Time | Speedup vs Python |
| :--- | :---: | :---: |
| **`Python json.load`** *(CPython C extension)* | 553.8 ms | 1.0x |
| **`ljson` (LisaacΩ)** | **63.0 ms** | **8.8x** |

---

## Build & Run

From the `Lisaac/` directory:

```powershell
# Compile with full optimizations (-boost)
.\bin\lisaac.exe projects\ljson\ljson.li -boost -q

# Run
.\projects\ljson\ljson.exe path\to\file.json
```

### Reproduce the Benchmark

```powershell
# Generate 20 MB JSON test file
python -c "import json; d=[{'id':i,'name':f'user_{i}','active':True,'score':i*1.5,'tags':['a','b','c']} for i in range(200000)]; open('projects/ljson/test_20mb.json','w').write(json.dumps(d))"

# Compare
$t1 = Measure-Command { .\projects\ljson\ljson.exe projects\ljson\test_20mb.json }
$t2 = Measure-Command { python -c "import json; json.load(open('projects/ljson/test_20mb.json'))" }
Write-Output "ljson (LisaacOmega): $($t1.TotalMilliseconds) ms"
Write-Output "Python json.load:    $($t2.TotalMilliseconds) ms"
```
