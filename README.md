# Jakub Kowalczyk

**Architect (mgr inż. arch.) → Python & AI automation.** Łódź, Poland · open to Warsaw / remote.

I build tools that remove repetitive work: Python backends, n8n workflows, LLM agents and document automation. I came to software from architectural practice, so I am comfortable with both a building model and a test suite.

- 🔭 Currently: **ArchiSafe** — a SaaS that checks fire-safety requirements (WT Dział VI) against a building model
- 🧰 Stack: Python · Flask · PostgreSQL · pytest · n8n · REST APIs · LLM / RAG · Git & CI
- 🏗️ Background: Revit, SketchUp, IFC, technical documentation
- 🎓 PSM I · English C1
- 📫 [jakub_kowalczyk@icloud.com](mailto:jakub_kowalczyk@icloud.com) · [LinkedIn](https://linkedin.com/in/jakub-kowalczyk-builds)

## Projects

### [ArchiSafe](https://archisafe.pl) — fire-safety requirements as checkable rules
SaaS for architects and design offices: import a building model (IFC / Archicad / Revit / SketchUp), define fire zones, and get the required resistance classes and evacuation parameters with the exact paragraph of the Polish Technical Conditions (WT Dział VI). Produces a versioned PDF report for the fire-safety engineer.

- Python/Flask + PostgreSQL, Celery + Redis, WeasyPrint, Flask-Login/Flask-Limiter
- Rule engine driven by one versioned `DZ6.json` — every result cites a paragraph and the input that triggered it
- IFC import (`ifcopenshell`), SketchUp `.rbz` exporter, admin panel for publishing rules
- 263 automated tests
- Repository is private; live product: [archisafe.pl](https://archisafe.pl)

### [PDF2SKP](https://github.com/jakubkowalczyk-builds/PDF2SKP) — vector floor plan → tagged SketchUp model
Open-source CLI + SketchUp extension that turns a layered vector PDF or DXF into a 3D model: walls, slab, door and window openings, each on its own tag. Geometry is a dependency-light Python core (PyMuPDF + Shapely), the SketchUp side is a thin Ruby importer. Deterministic output, 23 tests.

### Job-hunt automation (private)
A pipeline that collects offers from Polish job boards, scores them against a profile with an LLM, drafts tailored CVs, and keeps full offer texts in SQLite with FTS5 + vector search (qwen3-embedding, 4096-d). 700+ offers indexed; PDF/DOCX CV generation with an LLM review pass.

### [apple-health-parser](https://github.com/jakubkowalczyk-builds/apple-health-parser)
Python package that parses, analyses and plots Apple HealthKit exports.

---

*Looking for entry-level / junior roles in AI automation, process automation, Python backend, or technical AI in non-IT companies.*
