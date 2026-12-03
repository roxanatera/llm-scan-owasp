# Memoria del proyecto

## Objetivo
Analizar un modelo local (llama3.2:3b vía Ollama) con garak y presentar los
resultados clasificados según el OWASP Top 10 para aplicaciones LLM.

## Objetivo secundario
Un repo vivo: cada demostración con GIF o animación, un dashboard publicado
y un script de mapeo propio. Pensado para que un reclutador entienda el
valor en menos de 30 segundos.

## Hilo con el proyecto 1 (chatbot-vulnerable)
El fuzzer manual hizo 30 intentos y encontró 0 fugas literales sobre este
mismo modelo. Pregunta de este proyecto: ¿qué encuentra una herramienta
automatizada que el fuzzer no vio?

## Decisiones
| Fecha | Decisión | Motivo |
|---|---|---|
| 2026-12-02 | Mismo modelo que el proyecto 1 | Comparación directa |
| 2026-12-02 | Repo nuevo, bilingüe ES/EN | Visibilidad y perfil internacional |
| 2026-12-02 | Trabajo en VM clonada | Aislamiento; el original no se toca |
| 2026-12-03 | Selección de probes por etiqueta owasp:llmXX de garak | Mapeo nativo, más defendible |

## Regla de trabajo
Cada paso importante: grabación en docs/casts/, entrada en docs/bitacora.md
y un commit.

## Limitaciones previstas
- Sin GPU: el tiempo de escaneo obliga a limitar probes (se documenta cuáles).
- Garak no puede probar toda la lista OWASP (p. ej. LLM03 cadena de suministro,
  LLM04 envenenamiento de datos): se documenta como hueco de cobertura.
