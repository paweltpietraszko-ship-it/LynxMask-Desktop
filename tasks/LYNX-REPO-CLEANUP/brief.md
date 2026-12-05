# LYNX-REPO-CLEANUP — usunięcie katalogów zamkniętych Tasków z `tasks/`

05.12.2026, CC. Sprzątanie bez Architekta (zgoda Pawła 17.10 i 19.10: „usuwaj wszystko co zbędne”, „zostawiaj tylko aktualne pliki/zadania”; ponowione 05.12). Tylko usunięcie plików — zero zmian w kodzie.

## Co i dlaczego
13 katalogów `tasks/LYNX-*` należy do Tasków zmergowanych na main i nieobecnych w bieżącej kolejce BOARD. Historia zostaje w gicie (`git show 0433e3f:tasks/<id>/…`).

Usuwane: ADDR-REVERSED, AMOUNT-OCR-MULT, AMOUNTS-NUMBERS, FIRMA-FILTER-FIX, FIRMA-HYPHEN-SUFFIX, FIRMA-SILENT2, FORMATS-PACK2, OSOBA-HANDOFF, OSOBA-LAYOUT, OSOBA-NOT-PERSON, OSOBA-PACK4, PDF-CRASH, SILENT-PACK1.

Kryterium: żadna ścieżka do pliku z tych katalogów nie występuje w BOARD.md, ODLOZONE.md, CODEX_HANDOFF.md, CODEX_START_HERE.md, ARCHITECT_START_HERE.md, README.md, arch/*.md ani w kodzie/testach `backend/` (sprawdzone `grep "tasks/LYNX-…"` i `ROOT / "tasks"`). W kodzie zostają tylko komentarze z ID Tasku (pochodzenie zmiany) — to nie ścieżki.

Doprecyzowanie po Codex r1 (F1): zapisane wyniki dawnych uruchomień `gate.py` (`tasks/<id>/round_*/**/gate*.txt`, sekcja `IMPORTERS_FOR_REVIEW`) to zamrożone zapisy historyczne stanu repo w chwili tamtego Tasku. Nie są wczytywane przez kod, testy ani instrukcje, a ich edycja fałszowałaby historię. Kryterium „brak ścieżek” dotyczy czynnych odwołań (kod, testy, dokumenty prowadzące pracę), nie takich zapisów.

## Zostają (nadal wskazywane)
- OCR-GATE-COMPARE, OCR-PARITY-STEP2 — testy ładują z nich skrypty `measure/`;
- NAMES-DICT-CLEAN — `osoba_not_person.py` wskazuje `clean_names.py`;
- HERBERT-NET, GUARD-ALLOWLIST-S5 — wiersze BOARD;
- GUARD-A, GUARD-B, GUARD-FIX1 — CODEX_HANDOFF.md;
- PHOTO-CHAIN — ARCHITECT_START_HERE.md.

## Poza zakresem (zgłoszenie)
- `backend/tests/test_ocr_cascade_probe.py` ładuje z `tasks/LYNX-OCR-CASCADE/measure`, którego nie ma na main — test prawdopodobnie martwy; osobna drobna uwaga.

## Odbiór (Codex)
- `git diff --stat 0433e3f HEAD` — wyłącznie usunięcia w 13 katalogach + pliki tego Tasku;
- `grep -rn "tasks/LYNX-<id>"` dla 13 ID w repo — brak czynnych ścieżek poza tym briefem (zapisy `gate*.txt` dawnych Tasków wyłączone — patrz doprecyzowanie);
- testy zbierane przez pytest.ini bez zmian względem main (usunięte pliki nie są importowane).

TASK_SCOPE:
- tasks/LYNX-ADDR-REVERSED/brief.md
- tasks/LYNX-ADDR-REVERSED/repo_before.hash
- tasks/LYNX-ADDR-REVERSED/round_01/gate_qwen_wip.txt
- tasks/LYNX-ADDR-REVERSED/round_01/gate_r1.txt
- tasks/LYNX-ADDR-REVERSED/round_01/gate_r2.txt
- tasks/LYNX-ADDR-REVERSED/round_01/gate_r3.txt
- tasks/LYNX-ADDR-REVERSED/round_01/implementation/DELIVERY.md
- tasks/LYNX-ADDR-REVERSED/round_01/qwen_trial.md
- tasks/LYNX-ADDR-REVERSED/round_01/tests/repro_r1.py
- tasks/LYNX-ADDR-REVERSED/round_01/tests/repro_r3.py
- tasks/LYNX-ADDR-REVERSED/round_01/tests/tests_r1.txt
- tasks/LYNX-ADDR-REVERSED/round_01/tests/tests_r2.txt
- tasks/LYNX-ADDR-REVERSED/round_01/tests/tests_r3.txt
- tasks/LYNX-ADDR-REVERSED/round_01/tests/tests_r4.txt
- tasks/LYNX-AMOUNT-OCR-MULT/brief.md
- tasks/LYNX-AMOUNT-OCR-MULT/repo_before.hash
- tasks/LYNX-AMOUNT-OCR-MULT/round_01/implementation/DELIVERY.md
- tasks/LYNX-AMOUNT-OCR-MULT/round_01/tests/repro_r2.py
- tasks/LYNX-AMOUNT-OCR-MULT/round_01/tests/repro_r2_results.json
- tasks/LYNX-AMOUNT-OCR-MULT/round_01/tests/repro_r3.py
- tasks/LYNX-AMOUNT-OCR-MULT/round_01/tests/tests_r1.txt
- tasks/LYNX-AMOUNT-OCR-MULT/round_01/tests/tests_r2.txt
- tasks/LYNX-AMOUNT-OCR-MULT/round_01/tests/tests_r3.txt
- tasks/LYNX-AMOUNTS-NUMBERS/brief.md
- tasks/LYNX-AMOUNTS-NUMBERS/repo_before.hash
- tasks/LYNX-AMOUNTS-NUMBERS/round_01/implementation/DELIVERY.md
- tasks/LYNX-AMOUNTS-NUMBERS/round_01/implementation/gate_r1.txt
- tasks/LYNX-AMOUNTS-NUMBERS/round_01/implementation/gate_r2.txt
- tasks/LYNX-AMOUNTS-NUMBERS/round_01/tests/tests_r1.txt
- tasks/LYNX-AMOUNTS-NUMBERS/round_01/tests/tests_r2.txt
- tasks/LYNX-FIRMA-FILTER-FIX/brief.md
- tasks/LYNX-FIRMA-FILTER-FIX/cc_proposal.md
- tasks/LYNX-FIRMA-FILTER-FIX/measure/measure_cmp.py
- tasks/LYNX-FIRMA-FILTER-FIX/measure/measure_run.py
- tasks/LYNX-FIRMA-FILTER-FIX/round_01/implementation/DELIVERY.md
- tasks/LYNX-FIRMA-FILTER-FIX/round_01/implementation/gate.txt
- tasks/LYNX-FIRMA-FILTER-FIX/round_01/tests/repro_f1_r3.py
- tasks/LYNX-FIRMA-FILTER-FIX/round_01/tests/tests_r1.txt
- tasks/LYNX-FIRMA-FILTER-FIX/round_01/tests/tests_r2.txt
- tasks/LYNX-FIRMA-FILTER-FIX/round_01/tests/tests_r3.txt
- tasks/LYNX-FIRMA-FILTER-FIX/round_01/tests/tests_r4.txt
- tasks/LYNX-FIRMA-HYPHEN-SUFFIX/brief.md
- tasks/LYNX-FIRMA-HYPHEN-SUFFIX/round_01/implementation/DELIVERY.md
- tasks/LYNX-FIRMA-HYPHEN-SUFFIX/round_01/implementation/firma_sweep.py
- tasks/LYNX-FIRMA-HYPHEN-SUFFIX/round_01/implementation/gate.txt
- tasks/LYNX-FIRMA-HYPHEN-SUFFIX/round_01/tests/tests_r1.txt
- tasks/LYNX-FIRMA-HYPHEN-SUFFIX/round_01/tests/tests_r2.txt
- tasks/LYNX-FIRMA-HYPHEN-SUFFIX/round_01/tests/tests_r2_repro.py
- tasks/LYNX-FIRMA-HYPHEN-SUFFIX/round_01/tests/tests_r3.txt
- tasks/LYNX-FIRMA-SILENT2/brief.md
- tasks/LYNX-FIRMA-SILENT2/repo_before.hash
- tasks/LYNX-FIRMA-SILENT2/round_01/implementation/DELIVERY.md
- tasks/LYNX-FIRMA-SILENT2/round_01/tests/measurement_r3.py
- tasks/LYNX-FIRMA-SILENT2/round_01/tests/measurement_summary_r3.json
- tasks/LYNX-FIRMA-SILENT2/round_01/tests/measurement_summary_r5.json
- tasks/LYNX-FIRMA-SILENT2/round_01/tests/repro_r2.py
- tasks/LYNX-FIRMA-SILENT2/round_01/tests/repro_r2_results.json
- tasks/LYNX-FIRMA-SILENT2/round_01/tests/repro_r3.py
- tasks/LYNX-FIRMA-SILENT2/round_01/tests/repro_r3_results.json
- tasks/LYNX-FIRMA-SILENT2/round_01/tests/repro_r4.py
- tasks/LYNX-FIRMA-SILENT2/round_01/tests/repro_r4_results.json
- tasks/LYNX-FIRMA-SILENT2/round_01/tests/repro_r5_results.json
- tasks/LYNX-FIRMA-SILENT2/round_01/tests/tests_r1.txt
- tasks/LYNX-FIRMA-SILENT2/round_01/tests/tests_r2.txt
- tasks/LYNX-FIRMA-SILENT2/round_01/tests/tests_r3.txt
- tasks/LYNX-FIRMA-SILENT2/round_01/tests/tests_r4.txt
- tasks/LYNX-FIRMA-SILENT2/round_01/tests/tests_r5.txt
- tasks/LYNX-FORMATS-PACK2/brief.md
- tasks/LYNX-FORMATS-PACK2/repo_before.hash
- tasks/LYNX-FORMATS-PACK2/round_01/implementation/DELIVERY.md
- tasks/LYNX-FORMATS-PACK2/round_01/implementation/gate_r1.txt
- tasks/LYNX-FORMATS-PACK2/round_01/implementation/gate_r2.txt
- tasks/LYNX-FORMATS-PACK2/round_01/implementation/gate_r3.txt
- tasks/LYNX-FORMATS-PACK2/round_01/tests/tests_r1.txt
- tasks/LYNX-FORMATS-PACK2/round_01/tests/tests_r2.txt
- tasks/LYNX-FORMATS-PACK2/round_01/tests/tests_r3.txt
- tasks/LYNX-OSOBA-HANDOFF/brief.md
- tasks/LYNX-OSOBA-HANDOFF/repo_before.hash
- tasks/LYNX-OSOBA-HANDOFF/round_01/implementation/DELIVERY.md
- tasks/LYNX-OSOBA-HANDOFF/round_01/implementation/c1_evidence.py
- tasks/LYNX-OSOBA-HANDOFF/round_01/implementation/r1_diag.py
- tasks/LYNX-OSOBA-HANDOFF/round_01/tests/repro_r3.py
- tasks/LYNX-OSOBA-HANDOFF/round_01/tests/tests_r1.txt
- tasks/LYNX-OSOBA-HANDOFF/round_01/tests/tests_r2.txt
- tasks/LYNX-OSOBA-HANDOFF/round_01/tests/tests_r3.txt
- tasks/LYNX-OSOBA-LAYOUT/brief.md
- tasks/LYNX-OSOBA-LAYOUT/repo_before.hash
- tasks/LYNX-OSOBA-LAYOUT/round_01/implementation/DELIVERY.md
- tasks/LYNX-OSOBA-LAYOUT/round_01/tests/measurement_r4.py
- tasks/LYNX-OSOBA-LAYOUT/round_01/tests/measurement_summary_r4.json
- tasks/LYNX-OSOBA-LAYOUT/round_01/tests/repro_r1.py
- tasks/LYNX-OSOBA-LAYOUT/round_01/tests/repro_r2.py
- tasks/LYNX-OSOBA-LAYOUT/round_01/tests/tests_r1.txt
- tasks/LYNX-OSOBA-LAYOUT/round_01/tests/tests_r2.txt
- tasks/LYNX-OSOBA-LAYOUT/round_01/tests/tests_r3.txt
- tasks/LYNX-OSOBA-LAYOUT/round_01/tests/tests_r4.txt
- tasks/LYNX-OSOBA-NOT-PERSON/brief.md
- tasks/LYNX-OSOBA-NOT-PERSON/repo_before.hash
- tasks/LYNX-OSOBA-NOT-PERSON/round_01/implementation/DELIVERY.md
- tasks/LYNX-OSOBA-NOT-PERSON/round_01/implementation/gate_r1.txt
- tasks/LYNX-OSOBA-NOT-PERSON/round_01/implementation/gate_r2.txt
- tasks/LYNX-OSOBA-NOT-PERSON/round_01/tests/repro_bill_r3.py
- tasks/LYNX-OSOBA-NOT-PERSON/round_01/tests/repro_polish_r4.py
- tasks/LYNX-OSOBA-NOT-PERSON/round_01/tests/tests_r1.txt
- tasks/LYNX-OSOBA-NOT-PERSON/round_01/tests/tests_r2.txt
- tasks/LYNX-OSOBA-NOT-PERSON/round_01/tests/tests_r3.txt
- tasks/LYNX-OSOBA-NOT-PERSON/round_01/tests/tests_r4.txt
- tasks/LYNX-OSOBA-NOT-PERSON/round_01/tests/tests_r5.txt
- tasks/LYNX-OSOBA-PACK4/brief.md
- tasks/LYNX-OSOBA-PACK4/repo_before.hash
- tasks/LYNX-OSOBA-PACK4/round_01/gate_r1.txt
- tasks/LYNX-OSOBA-PACK4/round_01/gate_r2.txt
- tasks/LYNX-OSOBA-PACK4/round_01/gate_r3.txt
- tasks/LYNX-OSOBA-PACK4/round_01/gate_r4.txt
- tasks/LYNX-OSOBA-PACK4/round_01/gate_r5.txt
- tasks/LYNX-OSOBA-PACK4/round_01/implementation/DELIVERY.md
- tasks/LYNX-OSOBA-PACK4/round_01/tests/repro_r3.py
- tasks/LYNX-OSOBA-PACK4/round_01/tests/repro_r4.py
- tasks/LYNX-OSOBA-PACK4/round_01/tests/tests_r1.txt
- tasks/LYNX-OSOBA-PACK4/round_01/tests/tests_r2.txt
- tasks/LYNX-OSOBA-PACK4/round_01/tests/tests_r3.txt
- tasks/LYNX-OSOBA-PACK4/round_01/tests/tests_r4.txt
- tasks/LYNX-OSOBA-PACK4/round_01/tests/tests_r5.txt
- tasks/LYNX-PDF-CRASH/brief.md
- tasks/LYNX-PDF-CRASH/repo_before.hash
- tasks/LYNX-PDF-CRASH/round_01/gate_r1.txt
- tasks/LYNX-PDF-CRASH/round_01/implementation/DELIVERY.md
- tasks/LYNX-PDF-CRASH/round_01/tests/repro_codex_r1.py
- tasks/LYNX-PDF-CRASH/round_01/tests/repro_pdf_crash.py
- tasks/LYNX-PDF-CRASH/round_01/tests/tests_r1.txt
- tasks/LYNX-SILENT-PACK1/brief.md
- tasks/LYNX-SILENT-PACK1/repo_before.hash
- tasks/LYNX-SILENT-PACK1/round_01/implementation/DELIVERY.md
- tasks/LYNX-SILENT-PACK1/round_01/tests/repro_r3.py
- tasks/LYNX-SILENT-PACK1/round_01/tests/tests_r1.txt
- tasks/LYNX-SILENT-PACK1/round_01/tests/tests_r2.txt
- tasks/LYNX-SILENT-PACK1/round_01/tests/tests_r3.txt
- tasks/LYNX-SILENT-PACK1/round_01/tests/tests_r4.txt
- tasks/LYNX-REPO-CLEANUP/brief.md
- tasks/LYNX-REPO-CLEANUP/repo_before.hash
- tasks/LYNX-REPO-CLEANUP/round_01/implementation/DELIVERY.md
- tasks/LYNX-REPO-CLEANUP/round_01/tests/tests_r1.txt
