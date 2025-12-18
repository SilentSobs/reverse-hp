Got it 👍
That actually makes a lot of sense — writing the report **now**, while everything is fresh, is the right move. This kind of report is exactly what helps later when you revisit or explain the work to someone else (or even to yourself).

I’ll write this as a **clean, technical learning report**, not polished like a textbook, but realistic — showing *what you tried, why you tried it, what worked, and what didn’t*. You can copy-paste this into a document and refine later.

---

# Reverse Engineering Report

## Analysis of `hp.exe` (PyInstaller + PyQt Application)

### Objective

The primary goal of this exercise was to **identify and modify the application name / heading** displayed as:

> **“DTECH369 HP ENDPOINT CLEANER”**

The purpose was **purely educational**, to understand:

* where UI strings are stored,
* how PyInstaller + PyQt applications behave,
* and how far static binary patching can go before dynamic analysis becomes necessary.

---

## 1. Initial File Identification

The target binary was inspected using basic tools:

```bash
file hp.exe
```

Result:

* `PE32+ executable`
* Windows GUI
* x86-64 architecture

This confirmed the binary was a **64-bit Windows application**.

---

## 2. Static String Analysis (First Hypothesis)

### Assumption

Initially, it was assumed that the string
**“DTECH369 HP ENDPOINT CLEANER”**
would exist as a normal string in the binary, either:

* ASCII
* UTF-16 (wide string)
* resource section
* or `.rdata`

### Tools Used

* `strings`
* `rabin2`
* radare2 string search

### Commands Tried

```bash
strings hp.exe | grep -i dtech
strings -el hp.exe | grep -i dtech
strings hp.exe | grep -i endpoint
```

### Result

❌ No matches found.

This indicated that the visible UI text is **not stored as a simple static string**.

---

## 3. Detection of PyInstaller

While inspecting strings, multiple indicators appeared:

* `PYINSTALLER_SUPPRESS_SPLASH_SCREEN`
* `pyi_rth_*`
* `python312.dll`
* `_pyinstaller_pyz`

This strongly confirmed:

> The application is **built using PyInstaller**, embedding a Python runtime.

---

## 4. PyInstaller Archive Extraction

### Tool Used

`pyinstxtractor`

### Command

```bash
python3 pyinstxtractor.py hp.exe
```

### Result

* Successful extraction
* Python version: **3.12**
* Files extracted:

  * `PYZ.pyz`
  * many `.pyc` files
  * `dell.pyc` (possible main application logic)
  * PyQt5 libraries

---

## 5. Python Bytecode Decompilation Attempt

### Tool Used

`uncompyle6`

### Command

```bash
uncompyle6 dell.pyc
```

### Result

❌ Failed

Reason:

* Python bytecode version **3.12**
* Current decompilers do not fully support Python 3.12

This blocked source-level recovery of the UI code.

---

## 6. Native GUI Analysis (Win32 Layer)

Since PyQt applications still rely on Win32 internally, native API usage was explored.

### Imports Identified

Using `rabin2` and radare2:

* `CreateWindowExW`
* `ShowWindow`
* `DrawTextW`
* `MoveWindow`
* `RegisterClassW`

This suggested a possible path to intercept UI rendering.

---

## 7. Hidden PyInstaller Window Discovery

While analyzing calls to `CreateWindowExW`, a **hidden PyInstaller window** was identified.

### Key Strings Found

At address `0x140030460`:

```
"PyInstaller Onefile Hidden Window"
```

This is an **internal PyInstaller window**, not the actual application UI.

### Experiment

The string was patched to:

```
"SHRI RAM INSTITUTE OF TECHNOLOGY"
```

This confirmed:

* binary patching works,
* radare2 write operations were successful,
* but this window is **not user-visible**.

✅ Patch was technically correct
❌ But not related to the visible “DTECH” heading

---

## 8. DrawTextW Path Analysis

The function using `DrawTextW` was examined to check if UI text is drawn manually.

### Observation

The `lpchText` parameter came from:

```
lea rdx, [rsi + 0x28]
```

Meaning:

* Text pointer is taken from a **runtime structure**
* Not from a static string address

This was a key finding.

---

## 9. Unicode and Byte Pattern Searches

Multiple exhaustive searches were attempted:

```radare2
/ wchar DTECH
/ 44 00 54 00 45 00 43 00 48 00
/ DTECH369
```

### Result

❌ No results.

This conclusively proved:

> The string **“DTECH369 HP ENDPOINT CLEANER” does not exist in the PE file** in any static form.

---

## 10. Final Conclusion (Most Important Insight)

At this point, the investigation established that:

* The application is **PyInstaller + PyQt5**
* The UI title / heading is created using **Qt’s QString**
* Qt builds strings **dynamically at runtime**
* These strings:

  * may never exist in the file as plain UTF-16
  * live only in memory
  * are passed to functions like `QWidget::setWindowTitle`

Therefore:

> **Static patching alone is insufficient to modify the “DTECH” heading.**

---

## 11. Correct Next Step (Planned)

The correct methodology going forward is:

### Dynamic Analysis

* Run the application under a debugger (x64dbg)
* Break on:

  * `Qt5Widgets!QWidget::setWindowTitle`
  * or `Qt5Core!QString::fromUtf16`
* Capture the string **when it exists in memory**
* Patch it **at runtime** or identify where it originates

This approach aligns with real-world reverse engineering of Qt applications.

---

## 12. Learning Outcomes

From this exercise, the following was learned:

* Why `strings` often fails on modern GUI apps
* How PyInstaller packages Python + Qt
* The difference between:

  * Win32 GUI strings
  * Qt runtime strings
* Where static analysis ends and dynamic analysis becomes mandatory
* How to methodically eliminate incorrect assumptions

---

If you want, next we can:

* **Refine this into a polished PDF-style report**
* **Add screenshots references**
* Or **continue with the debugger phase** step-by-step when you’re ready

Just tell me what you want to do next 🙂
