# CTF Write-ups

Resoluciones documentadas de máquinas y retos. El objetivo de cada write-up no
es demostrar que llegué a la flag, sino dejar por escrito el razonamiento: qué
vi, qué hipótesis formulé, cuáles fallaron y por qué la que funcionó tenía
sentido.

Todos siguen la misma estructura: **Reconocimiento → Enumeración → Explotación →
Escalada de privilegios → Mitigación y lecciones aprendidas.**

## ⚠️ Regla de publicación

**Solo se publican máquinas retiradas.** Publicar la solución de una máquina
activa de HackTheBox rompe sus normas de uso, y hacerlo en un portafolio de
seguridad transmite exactamente lo contrario de lo que se busca en este sector:
criterio sobre qué se puede divulgar y cuándo.

- **HackTheBox:** solo máquinas retiradas.
- **TryHackMe:** permitidos según sus condiciones; comprobar la sala concreta.
- **Laboratorios propios:** siempre.

Ante la duda, no se publica.

## Write-ups

| Máquina / Reto | Plataforma | Dificultad | SO | Temas | Fecha |
| --- | --- | --- | --- | --- | --- |
| [RELLENAR: nombre](plantilla-writeup.md) | [RELLENAR] | [RELLENAR] | [RELLENAR] | [RELLENAR] | [RELLENAR] |

## Cómo añadir uno nuevo

1. Copia [`plantilla-writeup.md`](plantilla-writeup.md) a `proyectos/ctf/nombre-maquina.md`.
2. Confirma que la máquina está **retirada** antes de escribir una sola línea.
3. Rellena la plantilla y borra las secciones de instrucciones.
4. Añade la fila a la tabla de arriba.
5. Añade la página a `SUMMARY.md` — si no está ahí, GitBook no la muestra.
