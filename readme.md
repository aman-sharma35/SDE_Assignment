# SDE Assignment - Nov 2025

## 🧩 Problem Statement
You are given an array of time ranges representing when a system was active.  
Each range is an array `[start, end)` where both values are UNIX timestamps in milliseconds.

The goal is to **merge all overlapping or nearly continuous ranges** into non-overlapping, sorted intervals.  
If two ranges have a **gap smaller than a given threshold**, they should be considered continuous and merged.

---

## 📂 Files Included
- **my-module.js** — Contains the implementation of the `mergeTimeRanges` function.  
- **package.json** — Node module configuration file.  
- **README.md** — Documentation with approach and code explanation.

---