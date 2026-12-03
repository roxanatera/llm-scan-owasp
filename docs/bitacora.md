# Bitácora

## 00 · Preparación del entorno (2026-12-02) — sin grabación
- VM `llm-scan-lab`: clon de Ubuntu-24-AFO (solo estado actual), 10 GB RAM, 8 vCPU.
- Disco ampliado de 25 a 50 GB (VBoxManage) y LVM extendido: `/` pasó de 11 GB a 48 GB.
- Retirado el 2FA heredado del curso (solo en el clon): línea de pam_google_authenticator
  en /etc/pam.d/sshd y bloque del .bashrc. Copias .bak. La VM original no se tocó.
- Snapshot `01-base-limpia`.
- Ollama 0.40.18 ya instalado; llama3.2:3b ya descargado; velocidad medida: 16,4 tok/s.
- garak 0.17.1 en venv con Python 3.12.3.

## 01 · Smoke test (2026-12-03) — sin grabación
- `--report_prefix` es relativo a la carpeta de garak; se usa ruta absoluta.
- `--probes` está deprecado; se usa `--spec`.
- `probes.test.Test`: 8/8 PASS en 57 s. Informe en runs/00-smoke.report.jsonl.
- Timeout por defecto del generador Ollama: 30 s; subido a 300 s en config/garak-ollama.yaml.
