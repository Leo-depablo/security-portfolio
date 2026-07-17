# Análisis de vulnerabilidades

Estudios en profundidad de vulnerabilidades concretas o de clases de fallo. A
diferencia de un write-up de CTF, aquí no hay una flag: el objetivo es entender
**por qué existe el fallo**, cómo se explota en un entorno controlado y qué lo
habría evitado.

## Análisis publicados

| Análisis | Identificador | Componente afectado | Fecha |
| --- | --- | --- | --- |
| [RELLENAR: título] | [RELLENAR: CVE-AAAA-NNNNN o "N/A"] | [RELLENAR] | [RELLENAR] |

## Estructura recomendada

Cada análisis debería cubrir:

1. **Resumen ejecutivo** — qué es, a quién afecta y qué gravedad tiene, en un
   párrafo que entienda alguien no técnico.
2. **Componente afectado** — versiones vulnerables y versiones corregidas.
3. **Causa raíz** — el error concreto en el código o en el diseño. Esta es la
   sección que demuestra que entiendes el fallo y no solo el exploit.
4. **Prueba de concepto** — reproducción **en laboratorio propio**, con las
   versiones exactas y la configuración usada.
5. **Impacto real** — qué consigue un atacante y bajo qué precondiciones. Sé
   honesto: muchos CVE con puntuación alta requieren condiciones improbables.
6. **Detección** — cómo se vería en logs, tráfico o telemetría.
7. **Mitigación** — parche, workaround y controles compensatorios.
8. **Lecciones aprendidas** — qué te llevas como profesional.

## Ámbito

Las pruebas de concepto se ejecutan siempre sobre **software desplegado por mí
en mi propio laboratorio**. No se incluyen exploits contra sistemas de terceros
ni datos obtenidos de entornos que no controlo.
