# DELIVERY — LYNX-REPO-CLEANUP (round 01)

Baza `0433e3fbe8ba6f001e73b812ee37704992cd87c2` (main). Kod `b834e2b4f1a499e40ab7e9deacf201bc954a19c4`.

Zmiana: `git rm` 138 plików w 13 katalogach `tasks/LYNX-*` wymienionych w briefie. Kod, testy i dokumenty bez zmian.

gate.py (stdout, nagłówek dosłownie; lista EXCLUDED_ARTIFACTS = usunięte pliki + pliki Tasku):
```
STATUS: PASS
HEAD_SHA: b834e2b4f1a499e40ab7e9deacf201bc954a19c4
CHECKS: TASK_SCOPE / STALE_HEAD / GIT_DIFF / FROZEN_LOCK / DIFF_SCOPE / NEW_FILES / DELETED_FILES / RUFF / SIZE_FILE / SIZE_FUNC / RATIO / TOTAL_LINES
```

Odtworzenie dla Codexa:
- `git diff --stat 0433e3f b834e2b` — same usunięcia + brief/hash;
- `for t in <13 ID>; do git grep -n "tasks/LYNX-$t" b834e2b; done` — trafienia tylko w briefie tego Tasku;
- `git grep -n 'ROOT / "tasks"' b834e2b -- backend` — wskazują tylko OCR-GATE-COMPARE, OCR-PARITY-STEP2 (zostają) i OCR-CASCADE (brak już na main — zgłoszone w briefie, poza zakresem).
