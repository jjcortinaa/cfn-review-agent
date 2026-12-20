# PLAN.md - Fase 1: revisor de CloudFormation

Cada fase termina con algo ejecutable. No se pasa a la siguiente hasta cumplir el criterio de "hecho".

## Fase 0 - Preparación
- Crear el repo público, añadir CLAUDE.md, PLAN.md y DECISIONS.md.
- Instalar cfn-lint y comprobar que corre sobre una plantilla de prueba. Intentar cfn-nag (Ruby); si falla, decidir alternativa y anotarlo en DECISIONS.md.
- **Hecho cuando:** `cfn-lint plantilla.yaml` funciona en local y el repo tiene la estructura base.

## Fase 1 - Pipeline determinista
- Script que ejecuta las herramientas sobre una plantilla y devuelve los hallazgos en JSON (id de regla, recurso, mensaje).
- **Hecho cuando:** una plantilla con 2 problemas conocidos devuelve exactamente esos 2 hallazgos en JSON, con tests de pytest.

## Fase 2 - Agente básico + adaptador de modelos
- Adaptador único para llamar a un LLM (configurable por variable de entorno). Probar con un modelo gratuito o local.
- Agente que recibe plantilla + hallazgos y devuelve plantilla corregida + explicación.
- **Hecho cuando:** el agente corrige a mano 5 plantillas de ejemplo y se puede cambiar de modelo sin tocar código.

## Fase 3 - Bucle de verificación (tool use)
- Aplicar el arreglo, volver a ejecutar el pipeline, iterar hasta que pase o se agoten 3 intentos.
- Exponer las herramientas al agente como tool calls reales.
- **Hecho cuando:** en las 5 plantillas, el agente se corrige a sí mismo si el primer intento falla, y se registra cuántos intentos necesitó.

## Fase 4 - Trazas
- Registrar por ejecución: prompts, llamadas a herramientas con argumentos, modelo usado, latencia (ms), tokens y coste estimado, resultado final.
- **Hecho cuando:** cada ejecución deja un JSONL legible y un script resume latencia y coste medios.

## Fase 5 - Dataset y eval suite
- Reunir 100+ plantillas públicas (repos de ejemplos, comprobando licencias) y registrar su origen.
- Generar las trazas del agente sobre todas.
- **Leer y categorizar a mano las trazas** para sacar los modos de fallo principales. Anotarlos en DECISIONS.md.
- Checks deterministas: YAML válido, hallazgo resuelto, ningún recurso borrado, diff pequeño.
- Juez LLM (1-2): conserva la intención original, explicación correcta. Etiquetar a mano 100 casos y **medir el acuerdo juez vs. yo**; iterar el prompt del juez hasta un acuerdo aceptable.
- `run_evals.py` imprime la tabla de métricas (por check, coste y latencia).
- **Hecho cuando:** una sola orden lanza toda la suite y da una tabla de números reproducible.

## Fase 6 - CI
- Workflow de GitHub Actions que ejecuta tests y la eval suite en cada pull request.
- Guardar la métrica de la versión buena y fallar si baja de un umbral.
- Para ahorrar coste: cachear respuestas, y usar el juez solo cuando los checks deterministas pasan.
- **Hecho cuando:** un cambio de prompt que empeora el resultado queda en rojo y bloqueado (probarlo a propósito).

## Fase 7 - Router de modelos
- Clasificar cada hallazgo como simple o difícil. Simple: modelo barato. Difícil: modelo potente.
- Comparar antes/después: calidad (mismas métricas) frente a coste y latencia.
- **Hecho cuando:** hay un informe corto con el ahorro y la calidad perdida (o no) con el router.

## Cierre
- README en inglés con arquitectura, resultados y cómo ejecutarlo.
- Resumen en DECISIONS.md de lo aprendido y de los errores más frecuentes del agente.

---

## Fase 2 (futura) - Revisor de arquitectura
Reutiliza trazas, evals, CI y router. Cambia la entrada (diseño de varios servicios) y los casos, que se crean **inyectando fallos** en diseños sanos para conocer la respuesta correcta. No empezar hasta cerrar la Fase 1.
