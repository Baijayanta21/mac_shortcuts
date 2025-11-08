## File Processing Summary

| Step | Description | Input File | Output File |
|------|--------------|-------------|--------------|
| 1 | Read CSV (skip first 2 lines) | `old.csv` | - |
| 2 | Add new column `"new"` | `old.csv` | `old_passcode_updated.csv` |
| 3 | Save updated file with preserved header lines | - | `old_passcode_updated.csv` |
