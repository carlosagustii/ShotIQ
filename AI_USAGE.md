# Uso de IA en el desarrollo

Este documento cita las herramientas de IA generativa usadas para **desarrollar** ShotIQ, según la política de la asignatura. No describe la IA que forma parte del producto (el informe de scouting con NVIDIA), que está documentada en el README.

## Herramientas

| Herramienta | Proveedor | Para qué |
|---|---|---|
| Claude Code | Anthropic | Asistente de programación en los Proyectos II y III |

## Proyecto II (`v0.2.0`)

### Qué hice yo
- Elegir el dominio, el dataset y el problema: un modelo xG propio comparado con el de Understat.
- Diseñar la arquitectura en `docs/ARQUITECTURA.md`: etapas, features, protocolo de evaluación (split temporal, `GroupKFold` por partido, penaltis aparte), métricas por jugador, contrato de la API, decisiones de diseño, limitaciones y plan de entregas.
- Elegir el proveedor de IA generativa (NVIDIA NIM, recomendado en clase) y el modelo `nvidia/nemotron-3.5-bolt-e4b` tras probarlo con mi API key.
- Revisar el código, los resultados del modelo y la documentación generados.

### Qué generó Claude Code
A partir de `docs/ARQUITECTURA.md` y del código del Proyecto I:
- Los módulos `config.py`, `ingesta.py`, `features.py`, `train.py`, `evaluate.py`, `predictor.py` y `genai.py`; la función `player_metrics` de `metrics.py` y los comandos nuevos de `cli.py`.
- Los tests nuevos, la fixture del modelo mini (`conftest.py`) y `tests/fixtures/shots_mini.csv`.
- El README del Proyecto II, `.env.example` y los cambios del CI.

### Cómo se verificó
- Tests con pytest y un 99 % de cobertura; el comando del CI se ejecutó también en un entorno limpio.
- Pipeline ejecutado de extremo a extremo con los datos reales; las métricas del README salen de `models/xg_model.json`.
- Comprobaciones de sentido: el xG baja al alejarse de la portería, la calibración sigue la diagonal y el modelo mejora al baseline sin superar a Understat.

## Proyecto III (`v1.0.0-rc` / `v1.0.0`)

### Qué hice yo
- Escribir el plan de desarrollo con todas las decisiones de diseño cerradas:
  - API FastAPI síncrona con `/health`, `/predict`, `/players`, `/players/{id}/metrics`, `/analyze` y `/metrics`.
  - Dashboard Streamlit de una página con tres pestañas, que solo habla con la API.
  - NVIDIA como proveedor real y el mock solo como doble de pruebas, sin fallback automático.
  - Errores trazables con `request_id`, `/health` con checks y 503, y métricas en memoria.
  - Docker, docker-compose, Render y el job de Docker en el CI.
  - El guion de la demo.
- Elegir el nombre ShotIQ.
- Desplegar en Render con mi cuenta y mi API key, y verificar la demo en producción.
- Revisar y mergear los PR y crear los tags.

### Qué generó Claude Code
A partir de ese plan:
- La API (`src/football_shots/api/`) y sus tests, reutilizando el núcleo del Proyecto II.
- El dashboard (`dashboard/`).
- `Dockerfile`, `docker-compose.yml`, `render.yaml`, los scripts de `scripts/` y el job `docker` del CI.
- La documentación del Proyecto III (README, `docs/DOCUMENTACION.md` y `docs/ARQUITECTURA.md`).

### Cómo se verificó
- 149 tests sin red (mock y clientes falsos que simulan timeouts y errores del proveedor), con un 99 % de cobertura.
- Imagen Docker arrancada en modo mock con el smoke test en verde, igual que en el CI.
- Guion de la demo recorrido en local y en Render.

## Limitaciones del uso de IA
- El código generado sigue mis decisiones de diseño. Donde la IA propuso detalles concretos (hiperparámetros candidatos, texto del *system prompt*, formato de los logs), los revisé antes de aceptarlos.
- Los informes de NVIDIA los genera un LLM y pueden contener errores; el *system prompt* le obliga a usar solo las cifras recibidas.
