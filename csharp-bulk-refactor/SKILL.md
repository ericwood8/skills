---
name: csharp-bulk-refactor
description: Use when renaming a C# type used in many files, moving files to a new folder and namespace, or splitting several types out of one file, in a solution that also has T4 templates or docs naming those types. Trigger words - rename shape types, move to subfolder, split record out of plan file, using lines after namespace move, CS0246 after move.
---

# Bulk C# refactors

Use `C:\Github\tools\cs_refactor.py` (`rename`, `split`, `use`) instead of a one-off script; read its docstring.

## Order

1. `git status`: note what is already uncommitted, because a restore from git would lose it.
2. Decide the name and the namespace first. In this repo a folder is a namespace; moving a file to a folder means changing its `namespace` line and running `use` for every type in it.
3. `rename` (word boundary) or `git mv` plus the namespace edit, then `use NAMESPACE Type...`, then `split`.
4. Build the tests project, then the full suite on a CRLF copy.

## Traps found

- `git ls-files` alone misses untracked files: use `--cached --others --exclude-standard` (the tool does).
- Templates (`.tt`) name core types too and no compiler sees them: a moved type needs `<#@ import namespace #>` there, and a project's installed copy of an old template breaks until its Templates folder is replaced.
- Core files that hold template text in raw strings contain lines that start with `using`: never collect a file's usings with a plain line regex, only the header block above the first non-using line.
- Pruning unused usings: `dotnet format style --diagnostics IDE0005` did nothing here. The tool keeps a using only when a type of that namespace is named.
- A rename can collide with an existing type (`StockLedgerShape` existed, so `StockLedgerOf` became `StockLedgerTableShape`): grep the new name first.
- Never move a type and leave its doc `cref` behind; the split moves the `///` lines with it.
