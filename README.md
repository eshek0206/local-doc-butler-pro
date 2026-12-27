# Local Doc Butler Pro

Your documents. Your machine. Answers with receipts.

Private document Q&A and extraction for small local models (Ollama, qwen3:8b tested). Every answer carries a verbatim quote, verified by code. Version 0.2.0 adds a completion gate: the document butler does the work, the gate verifies the report — counts must reconcile, evidence quotes must exist verbatim in the source, missing evidence is auto-rejected. A format-repair layer fixes small JSON mistakes without ever changing numbers or quotes.

Download local-doc-butler-pro-0.2.0.zip from Releases, unzip, read README inside. Zero dependencies, Python standard library only.

Tested: 20 simulated trap documents, 77/77 fields; completion gate 20/20 trap cases, zero false accepts. Simulated tests on qwen3:8b / Mac-mini class hardware — not a real-world guarantee. Known limits: no OCR for scanned PDFs, some Chinese PDFs extract incompletely, retrieval is lexical not semantic, the gate verifies evidence exists and counts reconcile but cannot judge whether the source itself is true.

Feedback welcome via Issues.
