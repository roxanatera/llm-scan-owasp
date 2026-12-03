# 🔎 llm-scan-owasp

> Escaneo automatizado de un LLM local con **garak** y clasificación de resultados según el **OWASP Top 10 para LLM**.
> *Automated scan of a local LLM with **garak**, results mapped to the **OWASP Top 10 for LLM Applications**.*

**Estado / Status:** 🚧 en construcción / work in progress

## 🎯 Objetivo
Mi [proyecto anterior](https://github.com/TU_USUARIO/chatbot-vulnerable) atacó a mano `llama3.2:3b`: 30 intentos, 0 fugas.
Aquí lo escaneo con una herramienta automática y respondo: **¿qué encuentra garak que yo no vi?**

## 🗺️ Progreso
- [x] Entorno aislado (VM) con Ollama + llama3.2:3b + garak
- [x] Prueba de humo de garak (8/8 OK)
- [ ] Inventario: qué probes de garak cubren cada categoría OWASP
- [ ] Escaneo real
- [ ] Script de mapeo a OWASP LLM Top 10
- [ ] Dashboard
- [ ] Informe y hallazgos

## 📓 Bitácora
Cada paso, con sus decisiones y errores, en [`docs/bitacora.md`](docs/bitacora.md).

---
# English
Work in progress. Goal: scan `llama3.2:3b` with garak and map every finding to the OWASP Top 10 for LLM Applications, with a live dashboard and a custom mapping script.
