# CLAUDE.md

## Qué es este proyecto
Un agente que revisa plantillas de AWS CloudFormation: detecta problemas de seguridad y buenas prácticas, propone un arreglo, lo verifica con herramientas y explica el cambio. Está guiado por evals y tiene tests de regresión automáticos en CI/CD.

Es un proyecto de portfolio para roles de AI engineer / ML engineer. Sigue el enfoque "eval-driven agentic system": un problema real y estrecho, no un chatbot genérico.

## Los 4 componentes (todos obligatorios)
1. **Workflow-first + tool use.** Pipeline determinista (cfn-lint, cfn-nag) y encima una capa de IA con bucle agéntico: proponer arreglo -> volver a ejecutar las herramientas -> iterar (máx. 3 intentos).
2. **Observabilidad con trazas completas.** Registrar cada prompt, chunks/contexto, llamadas a herramientas, argumentos, latencia (ms) y coste en tokens.
3. **Análisis de errores real + evals calibrados.** Leer y categorizar 100+ trazas reales, aserciones deterministas en código y 1-2 LLM-as-judge validados contra mis etiquetas humanas.
4. **CI/CD + optimización de coste/latencia.** Cada cambio de prompt, lógica o router lanza la eval suite en GitHub Actions; si hay regresión, se bloquea. Un router manda los hallazgos simples a un modelo barato y los difíciles a uno potente.

## Restricciones
- **Coste cero o casi cero.** Tope de gasto en API: 5 EUR en total. Desarrollo con modelos gratuitos o locales siempre que se pueda.
- **Modelo intercambiable.** Toda llamada a un LLM pasa por un adaptador único; cambiar de proveedor debe ser cambiar una línea de configuración.
- **Solo material público o propio.** Nada de código, plantillas ni cuentas de AWS de mi empresa. No hace falta cuenta de AWS: todo corre en local.
- **Repo público.** No subir claves ni datos privados. Las claves van en variables de entorno.

## Cómo quiero que trabajes
- Soy yo quien construye; tú me guías y revisas. No me escribas todo el código: explícame qué hace cada parte y por qué, para que pueda defenderlo en una entrevista.
- Antes de programar una fase, propón un plan corto y lo discutimos.
- Fases pequeñas, un commit por cambio con mensaje claro. Cada fase termina con algo que se pueda ejecutar y comprobar.
- Escribe tests para el código normal (pytest). Las evals son aparte (ver `evals/`).
- Apunta en `DECISIONS.md` cada decisión de diseño con su motivo (qué se eligió, alternativas, por qué).
- Responde en español, directo y conciso.

## Stack (tentativo, discutible)
- Python 3.11+, pytest.
- cfn-lint (Python). cfn-nag necesita Ruby; si da problemas, valorar cfn-guard o checkov como alternativa.
- GitHub Actions para CI.
- Trazas en JSONL propio; valorar una herramienta open source local más adelante.

## Estructura prevista
```
src/            # agente, pipeline, router, adaptador de modelos
evals/          # casos, checks, juez, run_evals.py
data/           # plantillas públicas del dataset
traces/         # trazas generadas (no subir las pesadas)
tests/          # tests del código normal
PLAN.md  DECISIONS.md  CLAUDE.md
```

## Definición de "hecho" del proyecto
Repo público con README, eval suite de 100+ casos, juez calibrado con métrica de acuerdo contra mis etiquetas, CI que bloquea regresiones, y un informe corto con coste y latencia antes/después del router.
