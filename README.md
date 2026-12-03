# 🔎 llm-scan-owasp

> Escaneo automatizado de un LLM local con **garak** y clasificación de resultados según el **OWASP Top 10 para LLM**.
> *Automated scan of a local LLM with **garak**, results mapped to the **OWASP Top 10 for LLM Applications**.*

**Estado / Status:** 🚧 en construcción / work in progress

## 🎯 Objetivo
Mi [proyecto anterior](https://github.com/roxanatera/chatbot-vulnerable) atacó a mano `llama3.2:3b`: 30 intentos, 0 fugas.
Aquí lo escaneo con una herramienta automática y respondo: **¿qué encuentra garak que yo no vi?**

## 🎬 Evidencia 01 — Inventario de probes por categoría OWASP

![Inventario OWASP](docs/img/01-inventario-owasp.gif)

**Qué muestra:** garak etiqueta sus *probes* (los ataques) con la categoría OWASP LLM que evalúan (`owasp:llm01`…`owasp:llm10`). La grabación consulta esas etiquetas **sin atacar al modelo** y:

1. lista el entorno de prueba,
2. cuenta los probes de cada categoría LLM01 a LLM10,
3. cuenta cuántos prompts genera cada probe, para estimar el tiempo del escaneo real en CPU.

**Por qué importa:** no todas las categorías OWASP se pueden probar atacando un modelo ya desplegado. Saber qué cubre garak, y qué no, decide el alcance del informe.

Datos en bruto: [`docs/inventory/`](docs/inventory/) · Grabación original: [`docs/casts/01-inventario-owasp.cast`](docs/casts/01-inventario-owasp.cast) · Script: [`scripts/count_prompts.py`](scripts/count_prompts.py)

## 🗺️ Progreso
- [x] Entorno aislado (VM) con Ollama + llama3.2:3b + garak 0.17.1
- [x] Prueba de humo de garak
- [x] Inventario de probes por categoría OWASP (evidencia 01)
- [ ] Escaneo real
- [ ] Script de mapeo a OWASP LLM Top 10
- [ ] Dashboard
- [ ] Informe y hallazgos

## 📓 Bitácora
Cada paso, con sus decisiones y errores, en [`docs/bitacora.md`](docs/bitacora.md).

---
# English

## 🎬 Evidence 01 — Probe inventory by OWASP category
![OWASP inventory](docs/img/01-inventario-owasp.gif)

garak tags each probe with the OWASP LLM category it tests (`owasp:llm01`…`owasp:llm10`). This recording queries those tags **without attacking the model**: it lists the test environment, counts probes per category (LLM01–LLM10) and counts prompts per probe to estimate full-scan time on CPU. Not every OWASP category can be tested against a deployed model, so knowing what garak covers (and what it doesn't) defines the report's scope.

**Status:** work in progress. Goal: scan `llama3.2:3b` with garak and map every finding to the OWASP Top 10 for LLM Applications, with a dashboard and a custom mapping script.
