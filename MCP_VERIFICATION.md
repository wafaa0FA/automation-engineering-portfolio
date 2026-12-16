# MCP verification report

All 20 projects ship an **optional** MCP server (stdio). Every server was started as a real subprocess and driven by an MCP client session. For each one the audit (`mcp_audit.py` in the maintainer's tooling; the same checks are mirrored by each repo's `tests/test_mcp.py`) verified:
1. the server starts and tool discovery returns the documented tools;
2. tools run on the repo's bundled sample data and return structured results;
3. paths outside the `--allow` directories are refused, with a readable reason and no side effect;
4. writing/destructive tools do nothing without confirmation or in dry-run (or refuse to overwrite), and with confirmation they act and the effect is observed on disk.

Run on Windows 11, Python 3.13, mcp 2.3.0. A bug found by the audit and fixed in all 20 servers: under mcp 2.x, tool failures reached the client as a generic 'Error executing tool X' with no reason (so even path refusals were unexplained); each server now reports the real reason.

No MCP integration was added for its own sake: each project's CLI works fully without MCP, and MCP is installed only with the `[mcp]` extra.

| Project | Tools | Checks passed | Tools exposed |
|---|---|---|---|
| [autosort-file-organizer](https://github.com/wafaa0FA/autosort-file-organizer) | 4 | 18/18 | `preview_sort`, `sort_files`, `list_history`, `undo_sort` |
| [dupliclean-duplicate-finder](https://github.com/wafaa0FA/dupliclean-duplicate-finder) | 3 | 17/17 | `find_duplicates`, `quarantine_duplicates`, `restore_quarantine` |
| [dataclean-csv-cleaner](https://github.com/wafaa0FA/dataclean-csv-cleaner) | 2 | 14/14 | `profile_file`, `clean_file` |
| [pdf-autokit](https://github.com/wafaa0FA/pdf-autokit) | 6 | 17/17 | `pdf_info`, `pdf_extract_text`, `pdf_merge`, `pdf_split`, `pdf_rotate`, `pdf_compress` |
| [resumematch-resume-analyzer](https://github.com/wafaa0FA/resumematch-resume-analyzer) | 2 | 6/6 | `analyze_resume`, `analyze_text` |
| [backuppilot-incremental-backup](https://github.com/wafaa0FA/backuppilot-incremental-backup) | 4 | 13/13 | `create_backup`, `list_backups`, `verify_backup`, `restore_backup` |
| [imageflow-batch-image-processor](https://github.com/wafaa0FA/imageflow-batch-image-processor) | 1 | 11/11 | `process_images` |
| [videoflow-ffmpeg-batch-processor](https://github.com/wafaa0FA/videoflow-ffmpeg-batch-processor) | 2 | 11/11 | `probe_video`, `process_videos` |
| [scantotext-ocr-arabic-english](https://github.com/wafaa0FA/scantotext-ocr-arabic-english) | 2 | 6/6 | `list_ocr_languages`, `ocr_document` |
| [invoiceflow-invoice-extractor](https://github.com/wafaa0FA/invoiceflow-invoice-extractor) | 2 | 9/9 | `extract_invoices`, `export_invoices` |
| [reportpilot-sales-report-generator](https://github.com/wafaa0FA/reportpilot-sales-report-generator) | 2 | 12/12 | `sales_metrics`, `generate_report` |
| [stockguard-inventory-reorder](https://github.com/wafaa0FA/stockguard-inventory-reorder) | 2 | 9/9 | `analyze_inventory`, `export_inventory_report` |
| [expenseflow-expense-analyzer](https://github.com/wafaa0FA/expenseflow-expense-analyzer) | 3 | 13/13 | `summarize_spending`, `find_recurring_payments`, `export_categorized` |
| [docfactory-docx-generator](https://github.com/wafaa0FA/docfactory-docx-generator) | 2 | 9/9 | `template_fields`, `generate_documents` |
| [systempulse-system-monitor](https://github.com/wafaa0FA/systempulse-system-monitor) | 3 | 11/11 | `current_status`, `record_sample`, `summarize_history` |
| [loglens-log-analyzer](https://github.com/wafaa0FA/loglens-log-analyzer) | 2 | 6/6 | `summarize_log`, `search_log` |
| [integrityguard-file-integrity-monitor](https://github.com/wafaa0FA/integrityguard-file-integrity-monitor) | 2 | 14/14 | `check_integrity`, `create_baseline` |
| [secretguard-secret-scanner](https://github.com/wafaa0FA/secretguard-secret-scanner) | 2 | 12/12 | `scan_for_secrets`, `redact_secrets` |
| [repodoctor-repo-health-check](https://github.com/wafaa0FA/repodoctor-repo-health-check) | 1 | 7/7 | `audit_repository` |
| [localflow-yaml-workflow-runner](https://github.com/wafaa0FA/localflow-yaml-workflow-runner) | 3 | 11/11 | `list_actions`, `validate_workflow`, `run_workflow` |

**Total: 226/226 checks passed; 0 failed.**

Limits of this verification: it exercises the documented safeguards on sample data on one machine (Windows). It is not a security audit of the MCP SDK, and the directory restriction is a path-prefix check on resolved paths.
